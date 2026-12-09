<script setup>
import { useHead } from '@unhead/vue';
import PageHeader from '@/components/common/PageHeader.vue';

useHead({
  title: 'Pregledi - Poliklinika Eleos',
});

const serviceGroups = [
  {
    title: 'Preventivni pregledi',
    description: 'Redovan ginekološki pregled jednom godišnje najbolji je način da se eventualne promjene otkriju na vrijeme, dok su najlakše izlječive.',
    items: [
      'Ginekološki pregled',
      'Ultrazvučni pregled',
      'PAPA test',
      'Kolposkopija',
      'Uzimanje briseva',
    ],
  },
  {
    title: 'Trudnoća',
    description: 'Pratimo Vas od prvog ultrazvuka do poroda i nakon njega, sa pažnjom i strpljenjem koje ovaj period zaslužuje.',
    items: [
      'Vođenje trudnoće i redovni ultrazvučni pregledi',
      'CTG',
      'Savjetovanje za trudnice i priprema za porod',
      'Toaleta epiziotomije i kontrole nakon poroda',
    ],
  },
  {
    title: 'Dijagnostika i manje intervencije',
    description: 'Manje ginekološke intervencije obavljamo ambulantno, uz patohistološku analizu uzorka kada je to potrebno.',
    items: [
      'Biopsija grlića materice',
      'Polipektomija',
      'Ekscizija promjena',
      'Skidanje kondiloma radiotalasom',
      'Ekstrakcija spirale',
    ],
  },
  {
    title: 'Terapije i obrade',
    description: 'Terapije i obrade koje su dio ginekološkog liječenja ili oporavka nakon intervencije.',
    items: [
      'Intramuskularna i intravenska terapija',
      'Vaginalno ispiranje',
      'Toalet pesara',
      'Previjanje i obrada rane',
    ],
  },
];

const preparationTips = [
  'Pregled je najbolje zakazati van perioda menstruacije, posebno ako se radi PAPA test.',
  'Dva dana prije pregleda izbjegavajte odnose, vaginalne lijekove i ispiranja.',
  'Ponesite prethodne nalaze i spisak lijekova koje koristite.',
];
</script>

<template>
  <div class="min-h-screen pt-28 md:pt-40 pb-10">
    <div class="max-w-[1200px] mx-auto px-6">
      <PageHeader title="Pregledi" />

      <!-- Section Intro -->
      <div class="flex flex-col mb-10">
        <p class="text-gray-700 text-base md:text-lg leading-relaxed lg:w-5/6">
          Poliklinika Eleos posvećena je zdravlju žena. Na jednom mjestu nudimo kompletnu ginekološku i akušersku njegu - od preventivnih pregleda i dijagnostike, do vođenja trudnoće i manjih intervencija - uz savremenu opremu i toplu, profesionalnu atmosferu.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-5 gap-6 lg:gap-10">
        <!-- Left Column -->
        <div class="lg:col-span-2">
          <div class="lg:sticky lg:top-28 space-y-6">
            <img src="/images/lobby5.jpg" alt="Poliklinika Eleos ordinacija" class="w-full object-cover object-top rounded-2xl md:rounded-3xl h-[420px] lg:h-[560px]">
            <div class="hidden lg:flex flex-col border-l-4 border-accent pl-5 py-1">
              <p class="text-gray-700 text-base italic leading-relaxed">
                U Eleosu vjerujemo da svaka pacijentkinja zaslužuje pažnju, znanje i posvećenost. Naši pregledi nisu samo medicinska procedura - oni su početak puta ka boljem zdravlju i kvalitetnijem životu.
              </p>
            </div>
          </div>
        </div>

        <!-- Right Column -->
        <div class="lg:col-span-3 flex flex-col space-y-6">
          <!-- Section Ginekologija i akušerstvo -->
          <div class="service-card bg-linear-to-br from-cream to-white">
            <h2 class="service-title">Ginekologija i akušerstvo</h2>
            <p class="text-gray-700 text-base leading-relaxed">
              Preventivni ginekološki pregledi, ultrazvuk, PAPA test, kolposkopija, brisevi, dijagnostika i liječenje ginekoloških stanja, vođenje trudnoće, savjetovanje za trudnice i priprema za porod. Preglede obavlja dr Jelena Živanović, ginekolog-akušer sa preko 20 godina iskustva u radu sa ženama svih generacija.
            </p>
          </div>

          <div v-for="group in serviceGroups" :key="group.title" class="service-card">
            <h2 class="service-title">{{ group.title }}</h2>
            <p class="text-gray-700 text-base leading-relaxed">{{ group.description }}</p>
            <ul class="service-list">
              <li v-for="item in group.items" :key="item">{{ item }}</li>
            </ul>
          </div>

          <!-- Section Priprema za pregled -->
          <div class="service-card">
            <h2 class="service-title">Kako se pripremiti za pregled</h2>
            <ul class="service-list">
              <li v-for="tip in preparationTips" :key="tip">{{ tip }}</li>
            </ul>
          </div>

          <!-- Section CTA -->
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 rounded-2xl md:rounded-3xl bg-cream border border-accent/20 p-6 md:p-8">
            <div>
              <p class="font-semibold text-gray-900">Zanimaju Vas cijene?</p>
              <p class="text-sm text-gray-600 mt-1">Pogledajte kompletan cjenovnik ili nas pozovite za termin.</p>
            </div>
            <div class="flex flex-wrap gap-3 shrink-0">
              <RouterLink to="/cjenovnik"
                class="inline-flex items-center px-5 py-2.5 rounded-full border border-gray-300 bg-white text-gray-800 text-sm font-semibold tracking-wide hover:border-accent hover:text-accent-dark transition-colors">
                Cjenovnik &rarr;
              </RouterLink>
              <a href="tel:+38766012021"
                class="inline-flex items-center px-5 py-2.5 rounded-full bg-accent text-white text-sm font-semibold tracking-wide hover:bg-accent-dark transition-colors">
                +387 66 012 021
              </a>
            </div>
          </div>

          <!-- Section Footer (mobile) -->
          <div class="flex lg:hidden flex-col border-l-4 border-accent pl-5 py-1">
            <p class="text-gray-700 text-base italic leading-relaxed">
              U Eleosu vjerujemo da svaka pacijentkinja zaslužuje pažnju, znanje i posvećenost. Naši pregledi nisu samo medicinska procedura - oni su početak puta ka boljem zdravlju i kvalitetnijem životu.
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
@reference "@/assets/main.css";

.service-card {
  @apply flex flex-col rounded-2xl md:rounded-3xl border border-gray-200 bg-white p-6 md:p-8 shadow-sm
    transition-all duration-300 hover:border-accent/50 hover:shadow-md;
}

.service-title {
  @apply text-lg md:text-xl font-semibold text-accent-dark mb-3;
}

.service-list {
  @apply mt-3 space-y-2 text-gray-700;
}

.service-list li {
  @apply relative pl-5;
}

.service-list li::before {
  content: '';
  @apply absolute left-0 top-2.5 h-1.5 w-1.5 rounded-full bg-accent;
}
</style>
