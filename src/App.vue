
<script>
import AppHeader from "./components/AppHeader.vue";
import DashboardStats from "./components/DashboardStats.vue";
import AssignmentList from "./components/AssignmentList.vue";
import AssignmentForm from "./components/AssignmentForm.vue";

const API_URL =
  process.env.VUE_APP_API_URL || "http://localhost:3000/api";

export default {
  name: "App",

  components: {
    AppHeader,
    DashboardStats,
    AssignmentList,
    AssignmentForm,
  },

  data() {
    return {
      assignments: [],
      loading: true,
      error: "",
      saving: false,
      saveError: "",
      actionError: "",
      successMessage: "",
      editingAssignment: null,
      resetKey: 0,
    };
  },

  methods: {
    // Retrieve all assignments
    async fetchAssignments() {
      this.loading = true;
      this.error = "";

      try {
        const response = await fetch(API_URL);

        if (!response.ok) {
          throw new Error(
            "Failed to retrieve assignments."
          );
        }

        this.assignments = await response.json();
      } catch (error) {
        this.error = error.message;
      } finally {
        this.loading = false;
      }
    },

    // Add or update an assignment
    async saveAssignment(formData) {
      if (this.saving) return;

      this.saving = true;
      this.saveError = "";
      this.actionError = "";
      this.successMessage = "";

      const isEditing = Boolean(this.editingAssignment);

      try {
        const url = isEditing
          ? `${API_URL}/${this.editingAssignment._id}`
          : API_URL;

        const response = await fetch(url, {
          method: isEditing ? "PUT" : "POST",

          headers: {
            "Content-Type": "application/json",
          },

          body: JSON.stringify(formData),
        });

        const result = await response.json();

        if (!response.ok) {
          throw new Error(
            result.message || "Failed to save assignment."
          );
        }

        if (isEditing) {
          this.assignments = this.assignments.map(
            (assignment) =>
              assignment._id === result._id
                ? result
                : assignment
          );

          this.successMessage =
            "Assignment updated successfully!";
        } else {
          this.assignments.push(result);

          this.successMessage =
            "Assignment added successfully!";
        }

        this.sortAssignments();

        this.editingAssignment = null;
        this.resetKey++;
      } catch (error) {
        this.saveError = error.message;
      } finally {
        this.saving = false;
      }
    },

    // Populate the form for editing
    editAssignment(assignment) {
      if (this.saving) return;

      const selected =
        typeof assignment === "string"
          ? this.assignments.find(
              (item) => item._id === assignment
            )
          : assignment;

      if (!selected) return;

      this.editingAssignment = { ...selected };
      this.saveError = "";
      this.actionError = "";
      this.successMessage = "";

      this.$nextTick(() => {
        const form = document.querySelector(".form-section");

        if (form) {
          form.scrollIntoView({
            behavior: "smooth",
            block: "start",
          });
        }
      });
    },

    // Cancel editing
    cancelEdit() {
      if (this.saving) return;

      this.editingAssignment = null;
      this.saveError = "";
      this.resetKey++;
    },

    // Mark an assignment as completed
    async completeAssignment(assignment) {
      if (this.saving) return;

      const id =
        typeof assignment === "object"
          ? assignment._id
          : assignment;

      this.saving = true;
      this.actionError = "";
      this.successMessage = "";

      try {
        const response = await fetch(
          `${API_URL}/${id}/complete`,
          {
            method: "PATCH",

            headers: {
              "Content-Type": "application/json",
            },

            body: JSON.stringify({
              completed: true,
            }),
          }
        );

        const result = await response.json();

        if (!response.ok) {
          throw new Error(
            result.message ||
              "Failed to complete assignment."
          );
        }

        this.assignments = this.assignments.map(
          (item) =>
            item._id === id ? result : item
        );

        if (
          this.editingAssignment &&
          this.editingAssignment._id === id
        ) {
          this.editingAssignment = { ...result };
        }

        this.successMessage =
          "Assignment marked as completed!";
      } catch (error) {
        this.actionError = error.message;
      } finally {
        this.saving = false;
      }
    },

    // Delete an assignment
    async deleteAssignment(assignment) {
      if (this.saving) return;

      const id =
        typeof assignment === "object"
          ? assignment._id
          : assignment;

      const confirmed = window.confirm(
        "Are you sure you want to delete this assignment?"
      );

      if (!confirmed) return;

      this.saving = true;
      this.actionError = "";
      this.successMessage = "";

      try {
        const response = await fetch(
          `${API_URL}/${id}`,
          {
            method: "DELETE",
          }
        );

        const result = await response.json();

        if (!response.ok) {
          throw new Error(
            result.message ||
              "Failed to delete assignment."
          );
        }

        this.assignments = this.assignments.filter(
          (item) => item._id !== id
        );

        if (
          this.editingAssignment &&
          this.editingAssignment._id === id
        ) {
          this.editingAssignment = null;
          this.resetKey++;
          this.saveError = "";
        }

        this.successMessage =
          "Assignment deleted successfully!";
      } catch (error) {
        this.actionError = error.message;
      } finally {
        this.saving = false;
      }
    },

    // Sort assignments by due date
    sortAssignments() {
      this.assignments.sort(
        (a, b) =>
          new Date(a.dueDate) - new Date(b.dueDate)
      );
    },

    // Dismiss success notification
    dismissMessage() {
      this.successMessage = "";
    },
  },

  mounted() {
    this.fetchAssignments();
  },
};
</script>

<template>
  <div id="app">
    <AppHeader />

    <main class="main-container">
      <div class="page-heading">
        <h2>Assignment Dashboard</h2>

        <p>
          Manage your assignments and stay on top of deadlines.
        </p>
      </div>

      <p v-if="loading" class="loading-message">
        Loading assignments...
      </p>

      <div v-else-if="error" class="error-message">
        <p>{{ error }}</p>

        <button @click="fetchAssignments">
          Try Again
        </button>
      </div>

      <template v-else>
        <div
          v-if="successMessage"
          class="success-message"
          role="status"
        >
          <span>✓ {{ successMessage }}</span>

          <button
            @click="dismissMessage"
            aria-label="Dismiss notification"
          >
            ×
          </button>
        </div>

        <div
          v-if="actionError"
          class="error-message"
          role="alert"
        >
          {{ actionError }}
        </div>

        <DashboardStats
          :assignments="assignments"
        />

        <AssignmentForm
          :editing-assignment="editingAssignment"
          :saving="saving"
          :save-error="saveError"
          :reset-key="resetKey"
          @save-assignment="saveAssignment"
          @cancel-edit="cancelEdit"
        />

        <AssignmentList
          :assignments="assignments"
          @edit-assignment="editAssignment"
          @complete-assignment="completeAssignment"
          @delete-assignment="deleteAssignment"
        />
      </template>
    </main>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f3f6fb;
  color: #17243c;
}

#app {
  min-height: 100vh;
}

.main-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 30px 20px;
}

.page-heading h2 {
  font-size: 28px;
  margin: 0 0 8px;
}

.page-heading p {
  color: #64748b;
  margin: 0;
  font-size: 15px;
}

.loading-message {
  text-align: center;
  padding: 30px;
  color: #64748b;
}

.error-message {
  background-color: #fee2e2;
  color: #b91c1c;
  padding: 15px;
  border-radius: 8px;
  margin-top: 20px;
}

.error-message button {
  background-color: #b91c1c;
  color: white;
  border: none;
  padding: 10px 18px;
  border-radius: 6px;
  cursor: pointer;
}

.success-message {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 15px;
  background-color: #dcfce7;
  color: #166534;
  border: 1px solid #bbf7d0;
  padding: 15px 20px;
  border-radius: 8px;
  margin: 20px 0;
  font-size: 14px;
  font-weight: 500;
}

.success-message button {
  background: transparent;
  border: none;
  color: #166534;
  font-size: 24px;
  cursor: pointer;
}

@media (max-width: 600px) {
  .main-container {
    padding: 20px 15px;
  }

  .page-heading h2 {
    font-size: 24px;
  }
}
</style>
