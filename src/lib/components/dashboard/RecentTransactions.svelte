
<script lang="ts">
  type Transaction = {
    name: string;
    category: string;
    amount: number;
    date?: string;
    time?: string;
  };

  type Props = {
    transactions: Transaction[];
    onDelete: (index: number) => void;
  };

  let { transactions, onDelete }: Props = $props();
</script>

<article class="recent-card">
  <h3>Recent Transactions</h3>

  {#each transactions as transaction, index}
    <div class="transaction">
      <span>
        {transaction.name}
        <small>
          {transaction.category}
          • {transaction.date || 'Previous transaction'}
          • {transaction.time || 'Time unavailable'}
        </small>
      </span>

      <strong class:income={transaction.amount > 0}>
        {transaction.amount < 0 ? '-' : '+'}
        ₦{Math.abs(transaction.amount).toLocaleString()}
      </strong>

      <button
        class="delete"
        onclick={() => onDelete(index)}
      >
        Delete
      </button>
    </div>
  {/each}
</article>

<style>
  .recent-card {
    background: white;
    padding: 22px;
    border-radius: 16px;
    box-shadow: 0 3px 14px rgba(0, 0, 0, 0.04);
  }

  h3 {
    margin-top: 0;
    color: #073d2e;
    font-size: 17px;
  }

  .transaction {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 18px;
    padding: 20px 16px;
    border-bottom: 1px solid #edf1ee;
    border-radius: 10px;
  }

  .transaction span {
    flex: 1;
    min-width: 0;
    font-size: 14px;
    font-weight: 600;
    color: #263b32;
  }

  .transaction small {
    display: block;
    color: #89968f;
    font-size: 12px;
    font-weight: 400;
    margin-top: 7px;
    line-height: 1.6;
  }

  .transaction strong {
    font-size: 14px;
    color: #dc5555;
    white-space: nowrap;
  }

  .transaction strong.income {
    color: #078653;
  }

  .delete {
    background: transparent;
    color: #d9534f;
    border: 1px solid #f0cccc;
    padding: 7px 12px;
    border-radius: 7px;
    cursor: pointer;
    font-size: 12px;
    font-weight: 600;
  }

  @media (max-width: 500px) {
    .transaction {
      gap: 8px;
      padding: 16px 8px;
      flex-wrap: wrap;
    }
  }
</style>
