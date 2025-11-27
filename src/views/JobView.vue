<script setup>
import { ref, onMounted } from "vue";
import PulseLoader from "vue-spinner/src/PulseLoader.vue";
import { useRoute, RouterLink, useRouter } from "vue-router";
import BackButton from "@/assets/components/BackButton.vue";
import { useToast } from "vue-toastification";
import supabase from "../../../supabase";

// REACTIVE VARIABLES
const route = useRoute();
const router = useRouter();
const toast = useToast();
const jobId = route.params.id;
const job = ref([]);
const loading = ref(true);

// FUNCTIONS
// fetch job data
async function fetchData() {
  try {
    const { data, error } = await supabase
      .from("jobs") // 👈 make sure table name matches
      .select("*")
      .eq("id", jobId)
      .single(); // get single row

    if (error) {
      throw error;
    }

    console.log("Fetched job data:", data);
    job.value = data;
  } catch (err) {
    console.error("Error fetching job:", err);
    toast.error("Failed to load job.");
  } finally {
    loading.value = false;
  }
}

// delete job function
const deleteJob = async () => {
  try {
    const confirmDelete = window.confirm("Are you sure you want to delete this job?");
    if (!confirmDelete) return;

    const { error } = await supabase.from("jobs").delete().eq("id", jobId);

    if (error) throw error;

    toast.success("Job deleted successfully");
    router.push("/jobs");
  } catch (err) {
    console.error("Error deleting job:", err);
    toast.error("Failed to delete job.");
  }
};

// fetch data on component mount
onMounted(() => {
  fetchData();
});
</script>

<template>
  <div>
    <BackButton />
    <section v-if="!loading" class="bg-red-50">
      <div class="container m-auto py-10 px-6">
        <div class="grid grid-cols-1 md:grid-cols-70/30 w-full gap-6">
          <main>
            <div class="bg-white p-6 rounded-lg shadow-md text-center md:text-left">
              <div class="text-gray-500 mb-4">{{ job.type }}</div>
              <h1 class="text-3xl font-bold mb-4">{{ job.title }}</h1>
              <div
                class="text-gray-500 mb-4 flex align-middle justify-center md:justify-start"
              >
                <i class="pi pi-map-marker text-xl text-orange-700 mr-2"></i>
                <p class="text-orange-700">{{ job.location }}</p>
              </div>
            </div>

            <div class="bg-white p-6 rounded-lg shadow-md mt-6">
              <h3 class="text-red-800 text-lg font-bold mb-6">Job Description</h3>

              <p class="mb-4">
                {{ job.description }}
              </p>

              <h3 class="text-red-800 text-lg font-bold mb-2">Salary</h3>

              <p class="mb-4">{{ job.salary }}</p>
            </div>
          </main>

          <!-- Sidebar -->
          <aside>
            <!-- Company Info -->
            <div class="bg-white p-6 rounded-lg shadow-md">
              <h3 class="text-xl font-bold mb-6">Company Info</h3>

              <h2 class="text-2xl">{{ job.name }}</h2>

              <p class="my-2">
                {{ job.companyDescription }}
              </p>

              <hr class="my-4" />

              <h3 class="text-xl">Contact Email:</h3>

              <p class="my-2 bg-red-100 p-2 font-bold">
                {{ job.contactEmail }}
              </p>

              <h3 class="text-xl">Contact Phone:</h3>

              <p class="my-2 bg-red-100 p-2 font-bold">
                {{ job.contactPhone }}
              </p>
            </div>

            <!-- Manage -->
            <div class="bg-white p-6 rounded-lg shadow-md mt-6">
              <h3 class="text-xl font-bold mb-6">Manage Job</h3>
              <RouterLink
                :to="`/jobs/edit/${jobId}`"
                class="bg-red-500 hover:bg-red-600 text-white text-center font-bold py-2 px-4 rounded-full w-full focus:outline-none focus:shadow-outline mt-4 block"
                >Edit Job</RouterLink
              >

              <button
                @click="deleteJob"
                class="bg-red-500 hover:bg-red-600 text-white font-bold py-2 px-4 rounded-full w-full focus:outline-none focus:shadow-outline mt-4 block"
              >
                Delete Job
              </button>
            </div>
          </aside>
        </div>
      </div>
    </section>
    <div v-else class="text-center text-gray-500 py-6">
      <PulseLoader />
    </div>
  </div>
</template>
