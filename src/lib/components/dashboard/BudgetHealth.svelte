
<script lang="ts">
  type Props = {
    budgetHealth: string;
  };

  let { budgetHealth }: Props = $props();
</script>

<section class="health-card">
  <div>
    <h3>Monthly Budget Health</h3>
    <p>Your current financial position</p>
  </div>

  <strong
    class:health-safe={budgetHealth === 'Healthy'}
    class:health-warning={budgetHealth === 'Needs Attention'}
    class:health-danger={budgetHealth === 'Over Budget'}
  >
    {budgetHealth}
  </strong>
</section>

<style>
  .health-card {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    padding: 22px 24px;
    margin-bottom: 25px;
    background: white;
    border: 1px solid #e8eeeb;
    border-radius: 16px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
  }

  h3 {
    margin: 0 0 7px;
    color: #073d2e;
    font-size: 17px;
  }

  p {
    margin: 0;
    color: #718078;
    font-size: 13px;
  }

  strong {
    padding: 10px 16px;
    border-radius: 20px;
    font-size: 13px;
    white-space: nowrap;
  }

  .health-safe {
    background: #e5f4ec;
    color: #087443;
  }

  .health-warning {
    background: #fff4e5;
    color: #9a5b00;
  }

  .health-danger {
    background: #ffe8e8;
    color: #bd2525;
  }

  @media (max-width: 500px) {
    .health-card {
      align-items: flex-start;
      flex-direction: column;
    }
  }
</style>
