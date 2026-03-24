<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Budget-driven restocking recommendations based on demand forecasts</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error-message">{{ error }}</div>
    <div v-else>
      <!-- Budget Card -->
      <div class="card budget-card">
        <div class="budget-header">
          <div class="budget-label">Restocking Budget</div>
          <div class="budget-value">{{ formatCurrency(budget) }}</div>
        </div>
        <input type="range" class="budget-slider" v-model.number="budget" :min="budgetMin" :max="budgetMax" :step="sliderStep" />
        <div class="budget-range-labels">
          <span>{{ formatCurrency(budgetMin) }} (min)</span>
          <span>{{ formatCurrency(budgetMax) }} (all items)</span>
        </div>
        <div class="budget-stats">
          <div class="stat">
            <span class="stat-label">Items Recommended</span>
            <span class="stat-value">{{ recommendations.length }}</span>
          </div>
          <div class="stat">
            <span class="stat-label">Total Cost</span>
            <span class="stat-value">{{ formatCurrency(totalCost) }}</span>
          </div>
          <div class="stat">
            <span class="stat-label">Budget Remaining</span>
            <span class="stat-value" :class="budgetRemaining < 0 ? 'text-danger' : 'text-success'">{{ formatCurrency(budgetRemaining) }}</span>
          </div>
        </div>
      </div>

      <!-- Recommendations Card -->
      <div class="card recommendations-card">
        <div class="card-header">
          <h3>Recommended Restocking Items</h3>
          <p class="card-description">Sorted by highest demand growth</p>
        </div>
        <div v-if="recommendations.length === 0" class="empty-state">
          No items can be restocked at this budget.
        </div>
        <div v-else class="table-container">
          <table class="restock-table">
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Current Demand</th>
                <th>Forecasted Demand</th>
                <th>Demand Gap</th>
                <th>Unit Cost</th>
                <th>Qty to Order</th>
                <th>Line Total</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.sku">
                <td class="sku-cell">{{ item.sku }}</td>
                <td>{{ item.name }}</td>
                <td>{{ item.current_demand.toLocaleString() }}</td>
                <td class="forecasted-cell">{{ item.forecasted_demand.toLocaleString() }}</td>
                <td class="gap-cell">+{{ item.demand_gap.toLocaleString() }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td class="qty-cell">{{ item.quantity_ordered.toLocaleString() }}</td>
                <td class="total-cell">{{ formatCurrency(item.line_total) }}</td>
                <td>
                  <span class="badge" :class="item.is_partial ? 'badge-warning' : 'badge-success'">
                    {{ item.is_partial ? 'Partial' : 'Full Restock' }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Place Order -->
      <div class="order-actions">
        <div v-if="submittedOrder" class="success-banner">
          Order {{ submittedOrder.order_number }} submitted successfully.
          Expected delivery: {{ formatDate(submittedOrder.expected_delivery) }}.
          View in the Orders tab.
        </div>
        <button
          class="btn-primary place-order-btn"
          @click="placeOrder"
          :disabled="recommendations.length === 0 || submitting || !!submittedOrder"
        >
          {{ submitting ? 'Placing Order...' : 'Place Restock Order' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { formatCurrency } = useI18n()

    const loading = ref(true)
    const error = ref(null)
    const budgetData = ref(null)
    const budget = ref(0)
    const submitting = ref(false)
    const submittedOrder = ref(null)

    // Dynamic slider range from API data
    const budgetMin = computed(() => budgetData.value?.min ?? 0)
    const budgetMax = computed(() => budgetData.value?.max ?? 0)
    const sliderStep = computed(() => {
      const range = budgetMax.value - budgetMin.value
      if (range > 100000) return 1000
      if (range > 10000) return 100
      if (range > 1000) return 10
      return 1
    })

    // Init budget to max when data first loads
    watch(budgetMax, (val) => {
      if (budget.value === 0 && val > 0) budget.value = val
    })

    // Greedy recommendation algorithm - runs client-side as computed
    // Items from API are pre-sorted by demand_gap descending
    const recommendations = computed(() => {
      if (!budgetData.value?.items?.length) return []
      let remaining = budget.value
      const result = []
      for (const item of budgetData.value.items) {
        if (remaining <= 0) break
        if (item.full_restock_cost <= remaining) {
          result.push({
            ...item,
            quantity_ordered: item.demand_gap,
            line_total: item.full_restock_cost,
            is_partial: false
          })
          remaining -= item.full_restock_cost
        } else if (remaining >= item.unit_cost) {
          const qty = Math.floor(remaining / item.unit_cost)
          result.push({
            ...item,
            quantity_ordered: qty,
            line_total: parseFloat((qty * item.unit_cost).toFixed(2)),
            is_partial: true
          })
          remaining = 0
        }
        // if remaining < unit_cost: skip this item, try next
      }
      return result
    })

    const totalCost = computed(() =>
      recommendations.value.reduce((s, i) => s + i.line_total, 0)
    )
    const budgetRemaining = computed(() => budget.value - totalCost.value)

    const loadBudgetData = async () => {
      try {
        loading.value = true
        error.value = null
        budgetData.value = await api.getRestockBudgetRange()
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const formatDate = (dateString) => {
      return new Date(dateString).toLocaleDateString('en-US', {
        year: 'numeric', month: 'short', day: 'numeric'
      })
    }

    const placeOrder = async () => {
      if (!recommendations.value.length || submitting.value || submittedOrder.value) return
      submitting.value = true
      try {
        const payload = {
          budget: budget.value,
          items: recommendations.value
        }
        submittedOrder.value = await api.submitRestockOrder(payload)
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => { loadBudgetData() })

    return {
      loading,
      error,
      budgetData,
      budget,
      submitting,
      submittedOrder,
      budgetMin,
      budgetMax,
      sliderStep,
      recommendations,
      totalCost,
      budgetRemaining,
      formatCurrency,
      formatDate,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: #f8fafc;
  margin-bottom: 4px;
}

.page-header p {
  color: #64748b;
  margin-bottom: 24px;
}

.loading {
  text-align: center;
  padding: 3rem;
  color: #64748b;
}

.error-message {
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid rgba(239, 68, 68, 0.3);
  color: #ef4444;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: 0.938rem;
}

.card {
  background: #1e293b;
  border: 1px solid #334155;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 20px;
}

.budget-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 16px;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #94a3b8;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-value {
  font-size: 2rem;
  font-weight: 700;
  color: #f8fafc;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: #3b82f6;
  cursor: pointer;
  margin: 12px 0;
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #64748b;
  margin-bottom: 20px;
}

.budget-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  padding-top: 16px;
  border-top: 1px solid #334155;
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-label {
  font-size: 0.75rem;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.stat-value {
  font-size: 1.125rem;
  font-weight: 600;
  color: #e2e8f0;
}

.text-success {
  color: #10b981 !important;
}

.text-danger {
  color: #ef4444 !important;
}

.recommendations-card .card-header {
  margin-bottom: 16px;
}

.recommendations-card h3 {
  font-size: 1.125rem;
  font-weight: 600;
  color: #f8fafc;
  margin-bottom: 4px;
}

.card-description {
  font-size: 0.813rem;
  color: #64748b;
}

.empty-state {
  text-align: center;
  padding: 40px;
  color: #64748b;
}

.table-container {
  overflow-x: auto;
}

.restock-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}

.restock-table th {
  text-align: left;
  padding: 10px 16px;
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-bottom: 1px solid #334155;
}

.restock-table td {
  padding: 12px 16px;
  border-bottom: 1px solid #1e293b;
  color: #e2e8f0;
  vertical-align: middle;
}

.restock-table tr:hover td {
  background: #0f172a;
}

.sku-cell {
  font-weight: 600;
  color: #f8fafc;
  font-family: monospace;
}

.forecasted-cell {
  font-weight: 600;
  color: #f8fafc;
}

.gap-cell {
  color: #10b981;
  font-weight: 600;
}

.qty-cell {
  font-weight: 600;
}

.total-cell {
  font-weight: 600;
  color: #f8fafc;
}

.badge {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 600;
}

.badge-success {
  background: rgba(16, 185, 129, 0.15);
  color: #10b981;
}

.badge-warning {
  background: rgba(245, 158, 11, 0.15);
  color: #f59e0b;
}

.order-actions {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 16px;
  margin-top: 8px;
}

.success-banner {
  background: rgba(16, 185, 129, 0.1);
  border: 1px solid rgba(16, 185, 129, 0.3);
  border-radius: 8px;
  padding: 12px 20px;
  color: #10b981;
  font-size: 0.875rem;
  width: 100%;
}

.btn-primary {
  background: #3b82f6;
  color: white;
  border: none;
  padding: 10px 24px;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}

.btn-primary:hover:not(:disabled) {
  background: #2563eb;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.place-order-btn {
  min-width: 200px;
}
</style>
