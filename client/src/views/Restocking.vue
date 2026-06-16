<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Allocate budget and place restocking orders based on demand forecasts.</p>
    </div>

    <div v-if="orderSuccess" class="success-banner">
      <span>Order {{ lastOrderNumber }} placed successfully. Navigate to the Orders tab to view delivery status.</span>
      <button class="dismiss-btn" @click="orderSuccess = false">X</button>
    </div>

    <div v-if="orderError" class="error">{{ orderError }}</div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">Items Available</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card info">
          <div class="stat-label">Selected</div>
          <div class="stat-value">{{ selectedCount }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">Total Cost</div>
          <div class="stat-value">{{ fmt(totalCost) }}</div>
        </div>
        <div :class="['stat-card', remainingBudget >= 0 ? 'success' : 'danger']">
          <div class="stat-label">Remaining Budget</div>
          <div class="stat-value">{{ fmt(remainingBudget) }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Budget &amp; Settings</h3>
        </div>
        <div class="settings-body">
          <div class="settings-row">
            <div class="slider-section">
              <div class="slider-header">
                <label class="settings-label">Available Budget</label>
                <span class="budget-value">{{ fmt(budget) }}</span>
              </div>
              <input
                type="range"
                min="1000"
                max="500000"
                step="1000"
                v-model.number="budget"
                class="budget-slider"
              />
              <div class="summary-bar">
                {{ selectedCount }} items selected
                &middot; {{ fmt(totalCost) }} used
                &middot; <span :class="remainingBudget >= 0 ? 'remaining-positive' : 'remaining-negative'">{{ fmt(remainingBudget) }} remaining</span>
              </div>
            </div>
            <div class="lead-time-section">
              <label class="settings-label">Lead Time</label>
              <select v-model.number="leadDays" class="lead-select">
                <option :value="7">7 days</option>
                <option :value="14">14 days</option>
                <option :value="30">30 days</option>
              </select>
            </div>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
        </div>
        <div v-if="recommendations.length === 0" class="empty-state">
          No items available for restocking based on current demand forecasts.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th></th>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Current Demand</th>
                <th>Forecasted Demand</th>
                <th>Gap (qty)</th>
                <th>Unit Cost</th>
                <th>Line Total</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.item_sku">
                <td>
                  <input
                    type="checkbox"
                    :checked="selectedItems[item.item_sku]"
                    @change="toggleItem(item.item_sku)"
                    class="row-checkbox"
                  />
                </td>
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', trendBadgeClass(item.trend)]">{{ item.trend }}</span>
                </td>
                <td>{{ item.current_demand }}</td>
                <td><strong>{{ item.forecasted_demand }}</strong></td>
                <td>{{ item.quantity }}</td>
                <td>{{ fmt(item.unitCost) }}</td>
                <td><strong>{{ fmt(item.lineCost) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="place-order-row">
        <span class="order-summary">{{ selectedCount }} items &middot; {{ fmt(totalCost) }} total</span>
        <button
          class="btn-primary"
          :disabled="selectedCount === 0 || placing"
          @click="placeOrder"
        >
          {{ placing ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { useFilters } from '../composables/useFilters'
import { api } from '../api'

const fmt = (n) => n.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })

export default {
  name: 'Restocking',
  setup() {
    const { getCurrentFilters } = useFilters()

    const loading = ref(false)
    const error = ref(null)
    const demandForecasts = ref([])
    const inventoryItems = ref([])

    const budget = ref(50000)
    const leadDays = ref(14)
    const selectedItems = ref({})
    const pinnedItems = ref({})

    const placing = ref(false)
    const orderSuccess = ref(false)
    const orderError = ref(null)
    const lastOrderNumber = ref('')

    const recommendations = computed(() => {
      const invBySku = Object.fromEntries(inventoryItems.value.map(i => [i.sku, i]))
      const trendOrder = { increasing: 0, stable: 1 }
      return demandForecasts.value
        .filter(f => f.forecasted_demand > f.current_demand && invBySku[f.item_sku])
        .map(f => {
          const inv = invBySku[f.item_sku]
          const quantity = f.forecasted_demand - f.current_demand
          return { ...f, quantity, unitCost: inv.unit_cost, lineCost: quantity * inv.unit_cost }
        })
        .sort((a, b) => (trendOrder[a.trend] ?? 2) - (trendOrder[b.trend] ?? 2))
    })

    const selectedCount = computed(() =>
      Object.values(selectedItems.value).filter(Boolean).length
    )

    const totalCost = computed(() =>
      recommendations.value
        .filter(r => selectedItems.value[r.item_sku])
        .reduce((sum, r) => sum + r.lineCost, 0)
    )

    const remainingBudget = computed(() => budget.value - totalCost.value)

    watch(recommendations, () => {
      pinnedItems.value = {}
    }, { flush: 'sync' })

    watch([recommendations, budget], () => {
      let remaining = budget.value
      const next = {}
      for (const item of recommendations.value) {
        if (pinnedItems.value[item.item_sku] !== undefined) {
          next[item.item_sku] = pinnedItems.value[item.item_sku]
          if (next[item.item_sku]) remaining -= item.lineCost
        } else {
          next[item.item_sku] = item.lineCost <= remaining
          if (next[item.item_sku]) remaining -= item.lineCost
        }
      }
      selectedItems.value = next
    }, { immediate: true })

    const toggleItem = (sku) => {
      const newVal = !selectedItems.value[sku]
      pinnedItems.value = { ...pinnedItems.value, [sku]: newVal }
      selectedItems.value = { ...selectedItems.value, [sku]: newVal }
    }

    const trendBadgeClass = (trend) => {
      if (trend === 'increasing') return 'success'
      if (trend === 'stable') return 'info'
      return 'danger'
    }

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const filters = getCurrentFilters()
        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({ warehouse: filters.warehouse, category: filters.category })
        ])
        demandForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      placing.value = true
      orderError.value = null
      try {
        const selected = recommendations.value.filter(r => selectedItems.value[r.item_sku])
        const result = await api.createOrder({
          customer: 'Restocking (Internal)',
          lead_days: leadDays.value,
          items: selected.map(r => ({
            sku: r.item_sku,
            name: r.item_name,
            quantity: r.quantity,
            unit_price: r.unitCost
          }))
        })
        lastOrderNumber.value = result.order_number
        orderSuccess.value = true
      } catch (err) {
        orderError.value = 'Failed to place order. Please try again.'
      } finally {
        placing.value = false
      }
    }

    onMounted(loadData)

    return {
      loading,
      error,
      budget,
      leadDays,
      selectedItems,
      placing,
      orderSuccess,
      orderError,
      lastOrderNumber,
      recommendations,
      selectedCount,
      totalCost,
      remainingBudget,
      toggleItem,
      trendBadgeClass,
      placeOrder,
      fmt
    }
  }
}
</script>

<style scoped>
.settings-body {
  padding: 0.25rem 0;
}

.settings-row {
  display: flex;
  gap: 3rem;
  align-items: flex-start;
}

.slider-section {
  flex: 1;
}

.slider-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 0.625rem;
}

.settings-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  cursor: pointer;
}

.summary-bar {
  margin-top: 0.625rem;
  font-size: 0.813rem;
  color: #64748b;
}

.remaining-positive {
  color: #059669;
  font-weight: 600;
}

.remaining-negative {
  color: #dc2626;
  font-weight: 600;
}

.lead-time-section {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex-shrink: 0;
}

.lead-select {
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.5rem 0.75rem;
  font-size: 0.875rem;
  color: #0f172a;
  background: white;
  cursor: pointer;
  font-family: inherit;
}

.lead-select:focus {
  outline: none;
  border-color: #2563eb;
}

.row-checkbox {
  cursor: pointer;
  accent-color: #2563eb;
  width: 1rem;
  height: 1rem;
}

.empty-state {
  padding: 2rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.place-order-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
}

.order-summary {
  font-size: 0.938rem;
  color: #64748b;
  font-weight: 500;
}

.btn-primary {
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.875rem;
  color: white;
  cursor: pointer;
  transition: all 0.15s ease;
  font-family: inherit;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.success-banner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 8px;
  padding: 0.875rem 1rem;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  color: #065f46;
  font-weight: 500;
}

.dismiss-btn {
  background: none;
  border: none;
  color: #065f46;
  font-weight: 700;
  cursor: pointer;
  font-size: 0.875rem;
  padding: 0 0.25rem;
  flex-shrink: 0;
  font-family: inherit;
}

.dismiss-btn:hover {
  color: #064e3b;
}
</style>
