<script setup>
import { useHead } from '@unhead/vue';
import PriceBoard from '@/components/PriceBoard.vue';
import PageHeader from '@/components/common/PageHeader.vue';

useHead({
  title: 'Cjenovnik - Poliklinika Eleos',
});

const services = [
  {
    categoryName: "Ginekološke usluge",
    examinations: [
      { name: "Ginekološki pregled", price: 30 },
      { name: "Ultrazvučni pregled (prvi)", price: 50 },
      { name: "Ultrazvučni pregled kontrola", price: 40 },
      { name: "PAPA test", price: 30 },
      { name: "Kolposkopija", price: 50 },
      { name: "Toalet pesara", price: 30 },
      { name: "Vaginalno ispiranje", price: 30 },
      { name: "CTG", price: 20 },
      { name: "Uzimanje briseva", price: 30 },
      { name: "Ekstrakcija spirale", price: 30 },
      { name: "Toaleta epiziotomije", price: 30 },
      { name: "Previjanje rane", price: 20 },
      { name: "Previjanje sa vađenjem konaca", price: 30 },
      { name: "Ginekološki pregled i ultrazvuk", price: 70 },
      { name: "Ginekološki pregled, ultrazvuk, PAPA test", price: 100 },
      { name: "Ginekološki pregled, ultrazvuk, PAPA test, kolposkopija", price: 150 },
      { name: "Ginekološki pregled, ultrazvuk, PAPA test, kolposkopija, brisevi", price: 160 },
      { name: "Biopsija grlića sa PH nalazom", price: 150 },
      { name: "Polipektomija sa PH nalazom", price: 80 },
      { name: "Skidanje kondiloma (radiotalas)", price: 100 },
      { name: "Ekscizija sa PH nalazom", price: 100 },
      { name: "Hijaluron intimne regije", price: 400 },
      { name: "PRP tretman", price: 300 },
    ]
  },
  {
    categoryName: "Terapije i obrade",
    examinations: [
      { name: "Inhalacija", price: 10 },
      { name: "I.M. terapija", price: 20 },
      { name: "I.V. infuzija", price: 40 },
      { name: "Obrada rane", price: 10 },
      { name: "Intervencija radiotalasom", price: 100 },
    ]
  },
];
</script>

<template>
  <div class="min-h-screen pt-28 md:pt-40 pb-10">
    <div class="max-w-[1200px] mx-auto px-6">
      <PageHeader title="Cjenovnik" />

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-start">
        <PriceBoard :services="services.slice(0, 1)" />
        <div class="space-y-8">
          <PriceBoard :services="services.slice(1)" />

          <div class="rounded-2xl md:rounded-3xl bg-cream border border-accent/20 p-6 md:p-8">
            <h2 class="text-lg font-semibold text-gray-900">Zakažite pregled</h2>
            <p class="mt-2 text-gray-700 leading-relaxed">
              Za zakazivanje termina pozovite nas na jedan od brojeva ispod. Ukoliko niste sigurni koji pregled Vam je potreban, rado ćemo Vas posavjetovati.
            </p>
            <div class="mt-5 flex flex-wrap gap-3">
              <a href="tel:+38766012021"
                class="inline-flex items-center px-5 py-2.5 rounded-full bg-accent text-white text-sm font-semibold tracking-wide hover:bg-accent-dark transition-colors">
                +387 66 012 021
              </a>
              <a href="tel:+38765906938"
                class="inline-flex items-center px-5 py-2.5 rounded-full border border-gray-300 bg-white text-gray-800 text-sm font-semibold tracking-wide hover:border-accent hover:text-accent-dark transition-colors">
                +387 65 906 938
              </a>
            </div>
            <div class="mt-6 pt-5 border-t border-accent/20 space-y-1.5 text-sm text-gray-700">
              <div class="flex justify-between"><span>Ponedjeljak - Petak</span><span class="font-semibold text-gray-900">8:00 - 20:00</span></div>
              <div class="flex justify-between"><span>Subota</span><span class="font-semibold text-gray-900">9:00 - 15:00</span></div>
              <div class="flex justify-between"><span>Nedjelja</span><span class="font-semibold text-gray-400">Neradna</span></div>
            </div>
          </div>
        </div>
      </div>

      <p class="mt-8 text-sm text-gray-500">* Sve cijene u cjenovniku su informativnog karaktera.<br>Podaci ažurirani 8. decembra 2026.</p>
    </div>
  </div>
</template>
