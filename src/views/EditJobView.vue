<script setup>
import { useRoute, useRouter } from "vue-router";
import { reactive, onMounted } from "vue";
import { useToast } from "vue-toastification";
import supabase from "@/supabase";

// REACTIVE VARIABLES
const route = useRoute();
const router = useRouter();
const toast = useToast();
const jobId = route.params.id;
const form = reactive({
  type: "Full-Time",
  title: "",
  description: "",
  salary: "",
  location: "",
  name: "",
  companyDescription: "",
  contactEmail: "",
  contactPhone: "",
});

const state = reactive({
  job: {},
});
const loading = reactive({
  value: true,
});

// FUNCTIONS
// fetch job data for pre-filling the form
const fetchJob = async () => {
  try {
    const { data, error } = await supabase
      .from("jobs")
      .select("*")
      .eq("id", jobId)
      .single();

    if (error) throw error;

    form.title = data.title;
    form.type = data.type;
    form.location = data.location;
    form.description = data.description;
    form.salary = data.salary;
    form.name = data.name;
    form.companyDescription = data.companyDescription;
    form.contactEmail = data.contactEmail;
    form.contactPhone = data.contactPhone;
  } catch (err) {
    console.error("Error fetching job:", err);
    toast.error("Failed to load job.");
  } finally {
    loading.value = false;
  }
};
onMounted(() => {
  fetchJob();
});

// Handle form updating
const handleUpdate = async () => {
  try {
    const { data, error } = await supabase
      .from("jobs")
      .update({
        title: form.title,
        type: form.type,
        location: form.location,
        description: form.description,
        salary: form.salary,
        name: form.name,
        companyDescription: form.companyDescription,
        contactEmail: form.contactEmail,
        contactPhone: form.contactPhone,
      })
      .eq("id", jobId)
      .select()
      .single();

    if (error) throw error;

    toast.success("Job updated successfully!");
    router.push(`/jobs/${jobId}`);
  } catch (err) {
    console.error("Error updating job:", err);
    toast.error("Failed to update job.");
  }
};
</script>

<template>
  <section class="bg-red-50">
    <div class="container m-auto max-w-2xl py-24">
      <div class="bg-white px-6 py-8 mb-4 shadow-md rounded-md border m-4 md:m-0">
        <form @submit.prevent="handleUpdate">
          <h2 class="text-3xl text-center font-semibold mb-6">Edit Job</h2>

          <div class="mb-4">
            <label for="type" class="block text-gray-700 font-bold mb-2">Job Type</label>
            <select
              v-model="form.type"
              id="type"
              name="type"
              class="border rounded w-full py-2 px-3"
              required
            >
              <option value="Full-Time">Full-Time</option>
              <option value="Part-Time">Part-Time</option>
              <option value="Remote">Remote</option>
              <option value="Internship">Internship</option>
            </select>
          </div>

          <div class="mb-4">
            <label class="block text-gray-700 font-bold mb-2">Job Listing Name</label>
            <input
              v-model="form.title"
              type="text"
              id="title"
              name="title"
              class="border rounded w-full py-2 px-3 mb-2"
              placeholder="eg. City, Prefecture"
              required
            />
          </div>
          <div class="mb-4">
            <label for="description" class="block text-gray-700 font-bold mb-2"
              >Description</label
            >
            <textarea
              v-model="form.description"
              id="description"
              name="description"
              class="border rounded w-full py-2 px-3"
              rows="4"
              placeholder="Add any job duties, expectations, requirements, etc"
            ></textarea>
          </div>

          <div class="mb-4">
            <label for="type" class="block text-gray-700 font-bold mb-2">Salary</label>
            <select
              v-model="form.salary"
              id="salary"
              name="salary"
              class="border rounded w-full py-2 px-3"
              required
            >
              <option value="Under $50K">Under ￥500,000</option>
              <option value="￥500,000 - ￥600,000">￥500,000 - ￥600,000</option>
              <option value="￥600,000 - ￥700,000">￥600,000 - ￥700,000</option>
              <option value="￥700,000 - ￥800,000">￥700,000 - ￥800,000</option>
              <option value="￥800,000 - ￥900,000">￥800,000 - ￥900,000</option>
              <option value="￥900,000 - ￥1,000,000">￥900,000 - ￥1,000,000</option>
              <option value="￥1,000,000 - ￥1,250,000">￥1,000,000 - ￥1,250,000</option>
              <option value="￥1,250,000 - ￥1,500,000">￥1,250,000 - ￥1,500,000</option>
              <option value="￥1,500,000 - ￥1,750,000">￥1,500,000 - ￥1,750,000</option>
              <option value="￥1,750,000 - ￥2,000,000">￥1,750,000 - ￥2,000,000</option>
              <option value="Over ￥2,000,000">Over ￥2,000,000</option>
            </select>
          </div>

          <div class="mb-4">
            <label class="block text-gray-700 font-bold mb-2">Location </label>
            <input
              v-model="form.location"
              type="text"
              id="location"
              name="location"
              class="border rounded w-full py-2 px-3 mb-2"
              placeholder="Company Location"
              required
            />
          </div>

          <h3 class="text-2xl mb-5">Company Info</h3>

          <div class="mb-4">
            <label for="name" class="block text-gray-700 font-bold mb-2"
              >Company Name</label
            >
            <input
              v-model="form.name"
              type="text"
              id="name"
              name="name"
              class="border rounded w-full py-2 px-3"
              placeholder="Company Name"
            />
          </div>

          <div class="mb-4">
            <label for="companyDescription" class="block text-gray-700 font-bold mb-2"
              >Company Description</label
            >
            <textarea
              v-model="form.companyDescription"
              id="companyDescription"
              name="companyDescription"
              class="border rounded w-full py-2 px-3"
              rows="4"
              placeholder="What does your company do?"
            ></textarea>
          </div>

          <div class="mb-4">
            <label for="contactEmail" class="block text-gray-700 font-bold mb-2"
              >Contact Email</label
            >
            <input
              v-model="form.contactEmail"
              type="email"
              id="contactEmail"
              name="contactEmail"
              class="border rounded w-full py-2 px-3"
              placeholder="Email address for applicants"
              required
            />
          </div>
          <div class="mb-4">
            <label for="contactPhone" class="block text-gray-700 font-bold mb-2"
              >Contact Phone</label
            >
            <input
              v-model="form.contactPhone"
              type="tel"
              id="contactPhone"
              name="contactPhone"
              class="border rounded w-full py-2 px-3"
              placeholder="Optional phone for applicants"
            />
          </div>

          <div>
            <button
              class="bg-red-500 hover:bg-red-600 text-white font-bold py-2 px-4 rounded-full w-full focus:outline-none focus:shadow-outline"
              type="submit"
            >
              Update Job
            </button>
          </div>
        </form>
      </div>
    </div>
  </section>
</template>
