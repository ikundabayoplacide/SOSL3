<template>
  <div class="min-h-screen bg-gray-50 font-sans">

    <!-- Header -->
    <header class="bg-blue-800 text-white py-6 px-4 shadow-md">
      <div class="max-w-5xl mx-auto flex items-center gap-4">
        <div class="bg-white rounded-full ">
          <img src="/soslogo.ico" />
        </div>
        <div>
          <p class="text-blue-200 text-sm uppercase tracking-widest">SOS Children's Villages Rwanda</p>
          <h1 class="text-2xl font-bold leading-tight">PDs Workshop  ESAF & WCNA</h1>
        </div>
      </div>
    </header>

    <!-- Hero Banner -->
    <section class="bg-blue-700 text-white py-12 px-4">
      <div class="max-w-5xl mx-auto text-center">
        <span class="bg-yellow-400 text-blue-900 text-xs font-bold uppercase px-3 py-1 rounded-full">5-Day Workshop</span>
        <h2 class="mt-4 text-3xl md:text-4xl font-extrabold leading-tight">
          Community & Family Empowerment<br class="hidden md:block" /> (CFE) Guidelines Development
        </h2>
        <p class="mt-4 text-blue-100 max-w-2xl mx-auto text-base">
          A joint initiative bringing together WCNA and ESAF regional teams to standardize CFE operations across all African program countries.
        </p>
      </div>
    </section>

    <!-- Main Content -->
    <main class="max-w-5xl mx-auto px-4 py-10 grid md:grid-cols-3 gap-8">

      <!-- About -->
      <div class="md:col-span-2 space-y-6">
        <div class="bg-white rounded-2xl shadow p-6">
          <h3 class="text-blue-800 font-bold text-lg mb-3">About the Workshop</h3>
          <p class="text-gray-600 leading-relaxed">
            SOS Children's Villages in Rwanda is hosting a five-day workshop that brings together the Joint SOS
            Western Central and Northern Africa (WCNA) and Eastern and Southern Africa (ESAF) teams. The primary
            objective is to develop Community Empowerment for Family Empowerment (CFE) guidelines that will
            standardize operations across all African program countries.
          </p>
        </div>

      </div>

      <!-- Sidebar -->
      <div class="space-y-6">

     

        <!-- Attendees -->
        <div class="bg-white rounded-2xl shadow p-6">
          <h3 class="text-blue-800 font-bold text-lg mb-4">Attendees</h3>
          <ul class="space-y-2 text-sm text-gray-600">
            <li v-for="attendee in attendees" :key="attendee" class="flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-blue-500 inline-block"></span>
              {{ attendee }}
            </li>
          </ul>
        </div>

      </div>
    </main>

    <!-- Footer -->
    <footer class="bg-blue-900 text-blue-200 text-center text-sm py-4 mt-6">
      © {{ new Date().getFullYear() }} SOS Children's Villages Rwanda. All rights reserved.
    </footer>

  </div>
</template>

<script setup>
const countries = [
  { name: 'Rwanda', flag: '🇷🇼' },
  { name: 'Kenya', flag: '🇰🇪' },
  { name: 'Uganda', flag: '🇺🇬' },
  { name: 'Ethiopia', flag: '🇪🇹' },
  { name: 'Zambia', flag: '🇿🇲' },
  { name: 'Zimbabwe', flag: '🇿🇼' },
  { name: 'Malawi', flag: '🇲🇼' },
  { name: 'Gambia', flag: '🇬🇲' },
  { name: 'Senegal', flag: '🇸🇳' },
  { name: 'Benin', flag: '🇧🇯' },
]

const attendees = [
  'Program Directors (10 countries)',
  'Regional Program Advisors (WCNA)',
  'Regional Program Advisors (ESAF)',
  'Program Support Associations (Sweden)',
]
</script>
