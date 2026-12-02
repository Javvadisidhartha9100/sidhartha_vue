
<script>
export default {
  name: "AssignmentForm",

  props: {
    editingAssignment: {
      type: Object,
      default: null,
    },

    saving: {
      type: Boolean,
      default: false,
    },

    saveError: {
      type: String,
      default: "",
    },

    resetKey: {
      type: Number,
      default: 0,
    },
  },

  emits: ["save-assignment", "cancel-edit"],

  data() {
    return {
      form: {
        title: "",
        course: "",
        description: "",
        dueDate: "",
        priority: "Medium",
        completed: false,
      },
      error: "",
    };
  },

  watch: {
    editingAssignment: {
      immediate: true,

      handler(assignment) {
        this.error = "";

        if (assignment) {
          this.form = {
            title: assignment.title,
            course: assignment.course,
            description: assignment.description,
            dueDate: String(assignment.dueDate || "").slice(0, 10),
            priority: assignment.priority,
            completed: assignment.completed === true,
          };
        } else {
          this.resetForm();
        }
      },
    },

    resetKey() {
      this.resetForm();
    },
  },

  methods: {
    submitForm() {
      if (this.saving) {
        return;
      }

      this.error = "";

      if (
        !this.form.title.trim() ||
        !this.form.course.trim() ||
        !this.form.description.trim() ||
        !this.form.dueDate
      ) {
        this.error = "Please fill in all required fields.";
        return;
      }

      if (
        !["Low", "Medium", "High"].includes(this.form.priority)
      ) {
        this.error = "Please select a valid priority.";
        return;
      }

      this.$emit("save-assignment", {
        ...this.form,
        title: this.form.title.trim(),
        course: this.form.course.trim(),
        description: this.form.description.trim(),
      });
    },

    resetForm() {
      this.form = {
        title: "",
        course: "",
        description: "",
        dueDate: "",
        priority: "Medium",
        completed: false,
      };

      this.error = "";
    },

    cancelForm() {
      if (this.saving) {
        return;
      }

      this.resetForm();
      this.$emit("cancel-edit");
    },
  },
};
</script>

<template>
  <section class="form-section">
    <div class="form-heading">
      <h2>
        {{ editingAssignment
          ? "Edit Assignment"
          : "Add New Assignment" }}
      </h2>

      <p>Enter your assignment details below.</p>
    </div>

    <form @submit.prevent="submitForm">
      <div
        v-if="error || saveError"
        class="form-error"
        role="alert"
      >
        {{ error || saveError }}
      </div>

      <div class="form-grid">
        <div class="form-group">
          <label for="title">
            Assignment Title *
          </label>

          <input
            id="title"
            v-model="form.title"
            type="text"
            placeholder="Enter assignment title"
            :disabled="saving"
            required
          />
        </div>

        <div class="form-group">
          <label for="course">
            Course Name *
          </label>

          <input
            id="course"
            v-model="form.course"
            type="text"
            placeholder="Enter course name"
            :disabled="saving"
            required
          />
        </div>

        <div class="form-group full-width">
          <label for="description">
            Description *
          </label>

          <textarea
            id="description"
            v-model="form.description"
            placeholder="Enter assignment description..."
            rows="4"
            :disabled="saving"
            required
          ></textarea>
        </div>

        <div class="form-group">
          <label for="dueDate">
            Due Date *
          </label>

          <input
            id="dueDate"
            v-model="form.dueDate"
            type="date"
            :disabled="saving"
            required
          />
        </div>

        <div class="form-group">
          <label for="assignmentPriority">
            Priority *
          </label>

          <select
            id="assignmentPriority"
            v-model="form.priority"
            :disabled="saving"
            required
          >
            <option value="Low">Low</option>
            <option value="Medium">Medium</option>
            <option value="High">High</option>
          </select>
        </div>
      </div>

      <div class="form-actions">
        <button
          type="submit"
          class="submit-button"
          :disabled="saving"
        >
          {{
            saving
              ? "Saving..."
              : editingAssignment
                ? "Save Changes"
                : "+ Add Assignment"
          }}
        </button>

        <button
          type="button"
          class="cancel-button"
          :disabled="saving"
          @click="cancelForm"
        >
          {{ editingAssignment
            ? "Cancel Edit"
            : "Clear Form" }}
        </button>
      </div>
    </form>
  </section>
</template>

<style scoped>
.form-section {
  background-color: white;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 25px;
  margin-top: 30px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.04);
}

.form-heading {
  margin-bottom: 24px;
}

.form-heading h2 {
  margin: 0 0 8px;
  font-size: 24px;
  color: #17243c;
}

.form-heading p {
  margin: 0;
  color: #64748b;
  font-size: 14px;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.full-width {
  grid-column: 1 / -1;
}

.form-group label {
  font-size: 14px;
  font-weight: 600;
  color: #334155;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 7px;
  font-size: 14px;
  font-family: inherit;
  color: #17243c;
  background-color: white;
}

.form-group textarea {
  resize: vertical;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: 2px solid #93c5fd;
  border-color: #2563eb;
}

.form-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 24px;
  padding-top: 20px;
  border-top: 1px solid #e2e8f0;
}

.submit-button,
.cancel-button {
  padding: 12px 20px;
  border-radius: 7px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
}

.submit-button {
  background-color: #2563eb;
  color: white;
  border: none;
}

.submit-button:hover {
  background-color: #1d4ed8;
}

.cancel-button {
  background-color: #f8fafc;
  color: #334155;
  border: 1px solid #cbd5e1;
}

.cancel-button:hover {
  background-color: #e2e8f0;
}

button:disabled,
input:disabled,
textarea:disabled,
select:disabled {
  opacity: 0.65;
  cursor: not-allowed;
}

.form-error {
  background-color: #fee2e2;
  color: #b91c1c;
  padding: 12px;
  border-radius: 6px;
  margin-bottom: 20px;
}

@media (max-width: 768px) {
  .form-grid {
    grid-template-columns: 1fr;
  }

  .form-section {
    padding: 18px;
  }
}

@media (max-width: 480px) {
  .form-actions {
    flex-direction: column;
  }

  .form-actions button {
    width: 100%;
  }
}
</style>
