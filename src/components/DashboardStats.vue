
<script>
export default {
  name: "DashboardStats",

  props: {
    assignments: {
      type: Array,
      required: true,
    },
  },

  computed: {
    totalAssignments() {
      return this.assignments.length;
    },

    completedAssignments() {
      return this.assignments.filter(
        (assignment) => assignment.completed
      ).length;
    },

    pendingAssignments() {
      return this.assignments.filter(
        (assignment) => !assignment.completed
      ).length;
    },

    overdueAssignments() {
      const today = new Date();
      today.setHours(0, 0, 0, 0);

      return this.assignments.filter((assignment) => {
        const dueDate = new Date(
          assignment.dueDate + "T00:00:00"
        );

        return !assignment.completed && dueDate < today;
      }).length;
    },
  },
};
</script>

<template>
  <section class="dashboard-stats">
    <div class="stat-card total">
      <span class="stat-icon">📋</span>
      <h2>{{ totalAssignments }}</h2>
      <p>Total Assignments</p>
    </div>

    <div class="stat-card completed">
      <span class="stat-icon">✅</span>
      <h2>{{ completedAssignments }}</h2>
      <p>Completed</p>
    </div>

    <div class="stat-card pending">
      <span class="stat-icon">⏳</span>
      <h2>{{ pendingAssignments }}</h2>
      <p>Pending</p>
    </div>

    <div class="stat-card overdue">
      <span class="stat-icon">⚠️</span>
      <h2>{{ overdueAssignments }}</h2>
      <p>Overdue</p>
    </div>
  </section>
</template>

<style scoped>
.dashboard-stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin: 25px 0;
}

.stat-card {
  background-color: white;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.06);
  border-left: 5px solid;
}

.stat-icon {
  font-size: 26px;
}

.stat-card h2 {
  font-size: 32px;
  margin: 12px 0 8px;
}

.stat-card p {
  margin: 0;
  color: #64748b;
  font-size: 14px;
  font-weight: 500;
}

.total {
  border-color: #2563eb;
  color: #2563eb;
}

.completed {
  border-color: #16a34a;
  color: #16a34a;
}

.pending {
  border-color: #d97706;
  color: #d97706;
}

.overdue {
  border-color: #dc2626;
  color: #dc2626;
}

@media (max-width: 900px) {
  .dashboard-stats {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .dashboard-stats {
    grid-template-columns: 1fr;
  }
}
</style>
