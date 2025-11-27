<script setup>
import JobListing from "@/assets/components/JobListing.vue";
import { ref, defineProps, onMounted } from "vue";
import { RouterLink } from "vue-router";
import PulseLoader from "vue-spinner/src/PulseLoader.vue";
import supabase from "../../../../supabase";

defineProps({
  limit: Number,
  showButton: {
    type: Boolean,
    default: false,
  },
});

const jobs = ref([]);
const loading = ref(true);

async function fetchData() {
  try {
    const { data, error } = await supabase.from("jobs").select("*");

    if (error) {
      throw error;
    }

    console.log("Fetched jobs data:", data);
    jobs.value = data;
  } catch (err) {
    console.error("Error fetching jobs:", err);
  } finally {
    loading.value = false;
  }
}

onMounted(() => {
  fetchData();
});
</script>

<template>
  <div>
    <section class="bg-red-50 px-4 py-10">
      <div class="container-xl lg:container m-auto">
        <h2 class="text-3xl font-bold text-center mb-8">Job Listings</h2>
        <div v-if="loading" class="text-center text-gray-500 py-6">
          <PulseLoader />
        </div>
        <div v-else class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <JobListing
            v-for="job in jobs.slice(0, limit || jobs.length)"
            :key="job.id"
            :job="job"
          />
        </div>
      </div>
    </section>
    <section v-if="showButton" class="m-auto max-w-lg my-10 px-6">
      <RouterLink
        to="/jobs"
        class="block bg-red-500 text-white text-center py-4 px-6 rounded-xl hover:bg-red-700"
        >View All Jobs</RouterLink
      >
    </section>
  </div>
</template>
