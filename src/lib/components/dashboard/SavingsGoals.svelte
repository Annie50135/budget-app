
<script lang="ts">
  const goals = [
    { name: 'Emergency Fund', saved: 92000, target: 150000 },
    { name: 'House Rent', saved: 85000, target: 120000 },
    { name: 'New Laptop', saved: 33000, target: 100000 }
  ];
</script>

<article class="savings-card">
  <h3>Savings Goals</h3>
  <p class="subtitle">Track your progress towards your goals</p>

  {#each goals as goal}
    <div class="goal">
      <div class="goal-heading">
        <strong>{goal.name}</strong>
        <span>{Math.round((goal.saved / goal.target) * 100)}%</span>
      </div>

      <div class="progress-track">
        <div
          class="progress-fill"
          style={`width: ${Math.min((goal.saved / goal.target) * 100, 100)}%`}
        ></div>
      </div>

      <p class="amount">
        ₦{goal.saved.toLocaleString()} saved
        <span>of ₦{goal.target.toLocaleString()}</span>
      </p>
    </div>
  {/each}
</article>

<style>
  .savings-card {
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

  .subtitle {
    color: #89958e;
    font-size: 13px;
    margin-bottom: 25px;
  }

  .goal {
    margin-bottom: 23px;
  }

  .goal-heading {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 10px;
    font-size: 13px;
    color: #263b32;
  }

  .goal-heading span {
    color: #008d58;
    font-weight: 700;
  }

  .progress-track {
    height: 9px;
    background: #edf2ef;
    border-radius: 20px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #008d58, #39bd83);
    border-radius: 20px;
  }

  .amount {
    color: #073d2e;
    font-size: 12px;
    font-weight: 600;
    margin-bottom: 0;
  }

  .amount span {
    color: #89958e;
    font-weight: 400;
  }
</style>
