<script lang="ts">
  type Category = {
  name: string;
  spent: number;
};

  type Props = {
    spendingCategories: Category[];
  };

  let { spendingCategories }: Props = $props();
</script>

<section class="spending-card">
  <div class="card-heading">
    <div>
      <h3>Spending by Category</h3>
      <p>Your actual spending breakdown</p>
    </div>
  </div>

  {#each spendingCategories as category}
    <div class="category-item">
      <div class="category-heading">
        <strong>{category.name}</strong>
        <span>₦{category.spent.toLocaleString('en-NG')}</span>
      </div>

      <div class="progress-track">
        <div
          class="progress-fill"
          style={`width: ${category.spent > 0 ? Math.min((category.spent / Math.max(...spendingCategories.map(item => item.spent))) * 100, 100) : 0}%`}
        ></div>
      </div>

      <p class="category-limit">
  Your spending in this category
</p>
    </div>
  {/each}
</section>

<style>
  .spending-card {
    background: white;
    padding: 24px;
    border: 1px solid #e8eeeb;
    border-radius: 16px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
  }

  .card-heading {
    margin-bottom: 24px;
  }

  h3 {
    margin: 0 0 7px;
    color: #073d2e;
    font-size: 17px;
  }

  .card-heading p {
    margin: 0;
    color: #718078;
    font-size: 13px;
  }

  .category-item {
    margin-bottom: 22px;
  }

  .category-item:last-child {
    margin-bottom: 0;
  }

  .category-heading {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 10px;
    font-size: 13px;
  }

  .category-heading strong {
    color: #263b32;
  }

  .category-heading span {
    color: #073d2e;
    font-weight: 600;
  }

  .progress-track {
    height: 9px;
    background: #edf2ef;
    border-radius: 20px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: #008d58;
    border-radius: 20px;
  }

  .category-limit {
    margin: 7px 0 0;
    color: #89958e;
    font-size: 11px;
  }
</style>