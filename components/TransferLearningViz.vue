<script setup></script>

<template>
  <div
    class="flex flex-row items-center justify-center text-xs font-sans w-full gap-2 text-gray-800 dark:text-gray-100"
  >
    <!-- Entrada -->
    <div
      class="px-2 py-2 border border-gray-400 rounded-md bg-white shadow-sm dark:bg-gray-800/[0.8] dark:border-gray-500 min-w-[70px]"
    >
      <div class="font-bold text-center">Imágenes</div>
      <div class="text-[0.65rem] text-center text-gray-500 dark:text-gray-300">
        224 x 224
      </div>
    </div>

    <div class="w-4 border-t-2 border-gray-400 dark:border-gray-400 relative">
      <div
        class="absolute -top-1.5 -right-1 w-3 h-3 border-t-2 border-r-2 border-gray-400 dark:border-gray-400 transform rotate-45"
      ></div>
    </div>

    <!-- Preprocesamiento -->
    <div
      class="px-2 py-2 border border-gray-400 rounded-md bg-white shadow-sm dark:bg-gray-800/[0.8] dark:border-gray-500 min-w-[100px]"
    >
      <div class="font-bold text-center">Procesamiento</div>
      <div class="text-[0.65rem] text-center text-gray-500 dark:text-gray-300">
        -1 a 1
      </div>
    </div>

    <div class="w-4 border-t-2 border-gray-400 dark:border-gray-400 relative">
      <div
        class="absolute -top-1.5 -right-1 w-3 h-3 border-t-2 border-r-2 border-gray-400 dark:border-gray-400 transform rotate-45"
      ></div>
    </div>

    <!-- Base -->
    <div
      class="px-3 py-3 border-2 border-purple-500 rounded-lg shadow-md bg-purple-50 dark:bg-[#2d1b4e] text-purple-900 dark:text-purple-100 dark:border-purple-400"
    >
      <div class="font-bold text-center">MobileNetV1 Base</div>
      <div class="text-[0.65rem] text-center opacity-90">
        (Pesos preentrenados)
      </div>
    </div>

    <div class="w-6 border-t-2 border-gray-400 dark:border-gray-400 relative">
      <div
        class="absolute -top-1.5 -right-1 w-3 h-3 border-t-2 border-r-2 border-gray-400 dark:border-gray-400 transform rotate-45"
      ></div>
    </div>

    <!-- Custom Head -->
    <div
      class="p-3 mt-1 border-2 border-dashed border-blue-400 rounded-xl bg-blue-50/50 dark:bg-[#1a2c4e] dark:border-blue-300 relative flex flex-row items-center gap-3"
    >
      <div
        class="absolute -top-3 left-1/2 transform -translate-x-1/2 bg-white dark:bg-gray-900 px-3 py-0.5 text-[0.65rem] font-bold text-blue-600 dark:text-blue-300 rounded-full border border-blue-200 dark:border-blue-400 whitespace-nowrap"
      >
        Nueva Cabeza
      </div>

      <div
        class="px-2 py-1.5 border border-blue-300 rounded bg-white shadow-sm text-center dark:bg-gray-800/[0.8] dark:border-blue-400 min-w-[80px]"
      >
        <div class="font-semibold">Global Avg Pool</div>
      </div>

      <div class="w-3 border-t-2 border-gray-400 dark:border-gray-400 relative">
        <div
          class="absolute -top-1 -right-0.5 w-2 h-2 border-t-2 border-r-2 border-gray-400 dark:border-gray-400 transform rotate-45"
        ></div>
      </div>

      <div
        class="px-2 py-1.5 border border-blue-300 rounded bg-white shadow-sm text-center dark:bg-gray-800/[0.8] dark:border-blue-400 min-w-[70px]"
      >
        <div class="font-semibold">Dropout</div>
      </div>

      <div class="w-3 border-t-2 border-gray-400 dark:border-gray-400 relative">
        <div
          class="absolute -top-1 -right-0.5 w-2 h-2 border-t-2 border-r-2 border-gray-400 dark:border-gray-400 transform rotate-45"
        ></div>
      </div>

      <div
        class="px-3 py-2 border-2 border-green-500 rounded-full bg-green-50 text-center font-bold text-green-700 shadow-md dark:bg-[#1a3824] dark:border-green-400 dark:text-green-300"
      >
        <div class="leading-tight text-[0.7rem]">Densa (Softmax)</div>
        <div
          class="text-[0.6rem] font-normal tracking-wide text-green-800 dark:text-green-200"
        >
          5 Clases
        </div>
      </div>
    </div>
  </div>
</template>
