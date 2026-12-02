
<script>
import AssignmentItem from "./AssignmentItem.vue";

export default {
  name: "AssignmentList",

  components: {
    AssignmentItem,
  },

  props: {
    assignments: {
      type: Array,
      required: true,
    },
  },

  emits: [
    "edit-assignment",
    "delete-assignment",
    "complete-assignment",
  ],

  data() {
    return {
      searchQuery: "",
      selectedPriority: "All",
      selectedStatus: "All",
    };
  },

  computed: {
    filteredAssignments() {
      const query = this.searchQuery.trim().toLowerCase();

      return this.assignments.filter((assignment) => {
        const matchesSearch =
          assignment.title.toLowerCase().includes(query) ||
          assignment.course.toLowerCase().includes(query) ||
          assignment.description.toLowerCase().includes(query);

        const matchesPriority =
          this.selectedPriority === "All" ||
          assignment.priority === this.selectedPriority;

        const matchesStatus =
          this.selectedStatus === "All" ||
          this.getStatus(assignment) === this.selectedStatus;

        return (
          matchesSearch &&
          matchesPriority &&
          matchesStatus
        );
      });
    },
  },

  methods: {
    getStatus(assignment) {
      if (assignment.completed) {
        return "Completed";
      }

      const today = new Date();
      today.setHours(0, 0, 0, 0);

      const dueDate = new Date(
        assignment.dueDate + "T00:00:00"
      );

      if (dueDate < today) {
        return "Overdue";
      }

      return "Pending";
    },

    resetFilters() {
      this.searchQuery = "";
      this.selectedPriority = "All";
      this.selectedStatus = "All";
    },

    editAssignment(assignment) {
      this.$emit("edit-assignment", assignment);
    },

    deleteAssignment(id) {
      this.$emit("delete-assignment", id);
    },

    completeAssignment(id) {
      this.$emit("complete-assignment", id);
    },
  },
};
</script>

<template>
  <section class="assignments-section">
    <div class="section-heading">
      <h2>My Assignments</h2>

      <span>
        {{ assignments.length }} assignments
      </span>
    </div>

    <div class="filter-panel">
      <div class="filter-grid">
        <div class="filter-group">
          <label for="search">Search Assignments</label>

          <input
            id="search"
            v-model="searchQuery"
            type="search"
            placeholder="Search by title, course or description..."
          />
        </div>

        <div class="filter-group">
          <label for="priority">Priority</label>

          <select
            id="priority"
            v-model="selectedPriority"
          >
            <option value="All">All Priorities</option>
            <option value="High">High Priority</option>
            <option value="Medium">Medium Priority</option>
            <option value="Low">Low Priority</option>
          </select>
        </div>

        <div class="filter-group">
          <label for="status">Status</label>

          <select
            id="status"
            v-model="selectedStatus"
          >
            <option value="All">All Statuses</option>
            <option value="Completed">Completed</option>
            <option value="Pending">Pending</option>
            <option value="Overdue">Overdue</option>
          </select>
        </div>
      </div>

      <div class="filter-footer">
        <span>
          Showing {{ filteredAssignments.length }}
          of {{ assignments.length }} assignments
        </span>

        <button
          class="reset-button"
          @click="resetFilters"
        >
          Reset Filters
        </button>
      </div>
    </div>

    <div
      v-if="filteredAssignments.length === 0"
      class="empty-state"
    >
      <span class="empty-icon">📋</span>

      <h3>No assignments found</h3>

      <p>Try changing your search or filters.</p>

      <button
        class="reset-button"
        @click="resetFilters"
      >
        Clear Filters
      </button>
    </div>

    <div v-else class="assignment-grid">
      <AssignmentItem
        v-for="assignment in filteredAssignments"
        :key="assignment._id"
        :assignment="assignment"
        @edit-assignment="editAssignment"
        @delete-assignment="deleteAssignment"
        @complete-assignment="completeAssignment"
      />
    </div>
  </section>
</template>

<style scoped>
.assignments-section {
  margin-top: 30px;
}

.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.section-heading h2 {
  margin: 0;
  font-size: 24px;
  color: #17243c;
}

.section-heading span {
  color: #64748b;
  font-size: 14px;
}

.filter-panel {
  background-color: white;
  padding: 22px;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.04);
  margin-bottom: 25px;
}

.filter-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 16px;
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.filter-group label {
  font-size: 14px;
  font-weight: 600;
  color: #334155;
}

.filter-group input,
.filter-group select {
  width: 100%;
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 7px;
  font-family: inherit;
  font-size: 14px;
  background-color: white;
  color: #17243c;
}

.filter-group input:focus,
.filter-group select:focus {
  outline: 2px solid #93c5fd;
  border-color: #2563eb;
}

.filter-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-top: 18px;
}

.filter-footer span {
  color: #64748b;
  font-size: 14px;
}

.reset-button {
  padding: 10px 16px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  background-color: #f8fafc;
  color: #334155;
  font-size: 13px;
  cursor: pointer;
}

.reset-button:hover {
  background-color: #e2e8f0;
}

.assignment-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.empty-state {
  background-color: white;
  border-radius: 12px;
  padding: 45px 20px;
  text-align: center;
  border: 1px solid #e2e8f0;
}

.empty-icon {
  font-size: 40px;
}

.empty-state h3 {
  color: #17243c;
}

.empty-state p {
  color: #64748b;
}

@media (max-width: 768px) {
  .filter-grid {
    grid-template-columns: 1fr;
  }

  .assignment-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  .filter-panel {
    padding: 16px;
  }

  .section-heading h2 {
    font-size: 20px;
  }

  .filter-footer {
    flex-wrap: wrap;
  }
}
</style>
