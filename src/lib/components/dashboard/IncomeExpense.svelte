<script lang="ts">
  type Props = {
    totalIncome: number;
    totalSpent: number;
    availableBalance: number;
  };

  let {
    totalIncome,
    totalSpent,
    availableBalance
  }: Props = $props();

  let maximumAmount = $derived(Math.max(totalIncome, totalSpent));
</script>

<article class="comparison-card">
  <h3>Income vs Expenses</h3>
  <p class="section-subtitle">Your financial overview</p>

  <div class="comparison-item">
    <div class="comparison-label">
      <span>Income</span>
      <strong class="income">₦{totalIncome.toLocaleString('en-NG')}</strong>
    </div>

    <div class="comparison-track">
      <div
        class="comparison-income"
        style={`width: ${maximumAmount > 0 ? (totalIncome / maximumAmount) * 100 : 0}%`}
      ></div>
    </div>
  </div>

  <div class="comparison-item">
    <div class="comparison-label">
      <span>Expenses</span>
      <strong class="expense-text">₦{totalSpent.toLocaleString('en-NG')}</strong>
    </div>

    <div class="comparison-track">
      <div
        class="comparison-expense"
        style={`width: ${maximumAmount > 0 ? (totalSpent / maximumAmount) * 100 : 0}%`}
      ></div>
    </div>
  </div>

  <div class="comparison-summary">
    <span>Net balance</span>
    <strong>₦{availableBalance.toLocaleString('en-NG')}</strong>
  </div>
</article>

<style>
  .comparison-card {
    background: white;
    padding: 24px;
    border: 1px solid #e8eeeb;
    border-radius: 16px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
  }

  h3 {
    margin: 0 0 7px;
    color: #073d2e;
    font-size: 17px;
  }

  .section-subtitle {
    margin: 0 0 24px;
    color: #718078;
    font-size: 13px;
  }

  .comparison-item {
    margin-bottom: 22px;
  }

  .comparison-label {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 10px;
    font-size: 13px;
  }

  .comparison-track {
    height: 10px;
    background: #edf2ef;
    border-radius: 20px;
    overflow: hidden;
  }

  .comparison-income,
  .comparison-expense {
    height: 100%;
    border-radius: 20px;
  }

  .comparison-income {
    background: #008d58;
  }

  .comparison-expense {
    background: #e58b42;
  }

  .income {
    color: #087443;
  }

  .expense-text {
    color: #d36b35;
  }

  .comparison-summary {
    display: flex;
    justify-content: space-between;
    padding-top: 18px;
    border-top: 1px solid #edf2ef;
    color: #58665e;
    font-size: 13px;
  }

  .comparison-summary strong {
    color: #073d2e;
  }
</style>