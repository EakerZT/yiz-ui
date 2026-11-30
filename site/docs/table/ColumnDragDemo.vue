<template>
  <p class="demo-section-desc" style="margin-bottom: 12px">{{ t('demo.table.columnDragDesc') }}</p>
  <div style="height: 280px">
    <y-table
      v-model:column-order="order"
      :data="data"
      column-draggable
      bordered
      resize
      no
      show-footer
      :footer-method="footer"
    >
      <y-table-column :label="t('demo.table.product')" field="product" width="180px" fixed="left" />
      <y-table-column :label="t('demo.table.category')" field="category" width="220px" />
      <y-table-column :label="t('demo.table.quantity')" field="quantity" width="160px" sortable />
      <y-table-column :label="t('demo.table.unitPrice')" field="unitPrice" width="200px" sortable />
      <y-table-column :label="t('demo.table.amount')" field="amount" width="180px" fixed="right" />
    </y-table>
  </div>
  <p style="margin-top: 12px">{{ order.join(' → ') }}</p>
</template>

<script lang="ts" setup>
import { computed, ref } from 'vue'
import { useLocale, type TableFooterMethod } from 'yiz-ui'

const t = useLocale()
const order = ref(['product', 'category', 'quantity', 'unitPrice', 'amount'])
const data = computed(() => [
  { product: 'YIZ-001', category: t('demo.common.electronics'), quantity: 3, unitPrice: 2999, amount: 8997 },
  { product: 'YIZ-002', category: t('demo.common.clothing'), quantity: 8, unitPrice: 399, amount: 3192 },
  { product: 'YIZ-003', category: t('demo.common.food'), quantity: 12, unitPrice: 89, amount: 1068 },
])
const footer: TableFooterMethod = ({ data }) => [
  {
    key: 'total',
    cells: {
      product: t('demo.table.total'),
      quantity: data.reduce((sum, row) => sum + Number(row.quantity), 0),
      amount: data.reduce((sum, row) => sum + Number(row.amount), 0),
    },
  },
]
</script>
