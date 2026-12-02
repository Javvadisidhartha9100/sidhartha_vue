
<script>
export default {
  name: "AssignmentItem",

  props: {
    assignment: {
      type: Object,
      required: true,
    },
  },

  emits: [
    "edit-assignment",
    "delete-assignment",
    "complete-assignment",
  ],

  computed: {
    isOverdue() {
      const today = new Date();
      today.setHours(0, 0, 0, 0);

      const dueDate = new Date(
        this.assignment.dueDate + "T00:00:00"
      );

      return !this.assignment.completed && dueDate < today;
    },

    status() {
      if (this.assignment.completed) {
        return "Completed";
      }

      if (this.isOverdue) {
        return "Overdue";
      }

      return "Pending";
    },

    formattedDate() {
      const date = new Date(
        this.assignment.dueDate + "T00:00:00"
      );

      return date.toLocaleDateString("en-US", {
        year: "numeric",
        month: "short",
        day: "numeric",
      });
    },
  },

  methods: {
    editAssignment() {
      this.$emit("edit-assignment", this.assignment);
    },

    deleteAssignment() {
      this.$emit("delete-assignment", this.assignment._id);
    },

    completeAssignment() {
      this.$emit("complete-assignment", this.assignment._id);
    },
  },
};
</script>

<template>
  <article class="assignment-card">
    <div class="card-header">
      <h3>{{ assignment.title }}</h3>

      <span
        class="status"
        :class="status.toLowerCase()"
      >
        {{ status }}
      </span>
    </div>

    <p class="course">{{ assignment.course }}</p>

    <p class="description">
      {{ assignment.description }}
    </p>

    <div class="assignment-details">
      <span class="due-date">
        📅 Due: {{ formattedDate }}
      </span>

      <span
        class="priority"
        :class="assignment.priority.toLowerCase()"
      >
        {{ assignment.priority }} Priority
      </span>
    </div>

    <div class="card-actions">
      <button
        v-if="!assignment.completed"
        class="complete-button"
        @click="completeAssignment"
      >
        ✓ Mark Complete
      </button>

      <button
        class="edit-button"
        @click="editAssignment"
      >
        Edit
      </button>

      <button
        class="delete-button"
        @click="deleteAssignment"
      >
        Delete
      </button>
    </div>
  </article>
</template>

<style scoped>
.assignment-card {
  background-color: white;
  border-radius: 12px;
  padding: 22px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.06);
  border: 1px solid #e2e8f0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.card-header h3 {
  margin: 0;
  font-size: 20px;
  color: #17243c;
}

.course {
  color: #2563eb;
  font-size: 14px;
  font-weight: 600;
  margin: 10px 0;
}

.description {
  color: #64748b;
  font-size: 15px;
  line-height: 1.6;
  overflow-wrap: anywhere;
}

.status {
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
}

.completed {
  background-color: #dcfce7;
  color: #15803d;
}

.pending {
  background-color: #fef3c7;
  color: #92400e;
}

.overdue {
  background-color: #fee2e2;
  color: #b91c1c;
}

.assignment-details {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  margin: 20px 0;
  font-size: 14px;
}

.due-date {
  color: #475569;
}

.priority {
  font-weight: 600;
}

.high {
  color: #dc2626;
}

.medium {
  color: #d97706;
}

.low {
  color: #16a34a;
}

.card-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  border-top: 1px solid #e2e8f0;
  padding-top: 16px;
}

.card-actions button {
  border: none;
  border-radius: 6px;
  padding: 10px 16px;
  color: white;
  font-size: 13px;
  cursor: pointer;
  transition: opacity 0.2s;
}

.card-actions button:hover {
  opacity: 0.85;
}

.complete-button {
  background-color: #16a34a;
}

.edit-button {
  background-color: #2563eb;
}

.delete-button {
  background-color: #dc2626;
}

@media (max-width: 600px) {
  .assignment-card {
    padding: 16px;
  }

  .card-header h3 {
    font-size: 18px;
  }

  .card-actions button {
    flex: 1;
  }
}
</style>
