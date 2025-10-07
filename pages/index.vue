<template>
    <!-- The main element previously had no height/content, so its background wasn't visible. -->
    <main class="min-h-screen bg-blue-200 flex items-center justify-center">
        <div class="text-center space-y-4 p-8 rounded-xl bg-white/80 dark:bg-zinc-800/80 shadow dark:text-white backdrop-blur">
            <h1 class="text-3xl font-bold tracking-tight">Simple Calculator</h1>
            <div class="mx-auto w-full max-w-xs">
                <UiInput type="text" :value="value" :readonly="true" placeholder="0">
                    {{ value }}
                </UiInput>
            </div>
            <div class="grid grid-cols-4 gap-2">
                <UiButton @click="appendValue('7')">7</UiButton>
                <UiButton @click="appendValue('8')">8</UiButton>
                <UiButton @click="appendValue('9')">9</UiButton>
                <UiButton @click="appendValue('/')">/</UiButton>

                <UiButton @click="appendValue('4')">4</UiButton>
                <UiButton @click="appendValue('5')">5</UiButton>
                <UiButton @click="appendValue('6')">6</UiButton>
                <UiButton @click="appendValue('*')">*</UiButton>

                <UiButton @click="appendValue('1')">1</UiButton>
                <UiButton @click="appendValue('2')">2</UiButton>
                <UiButton @click="appendValue('3')">3</UiButton>
                <UiButton @click="appendValue('-')">-</UiButton>

                <UiButton class="col-span-2" @click="appendValue('0')">0</UiButton>
                <UiButton @click="appendValue('.')">.</UiButton>
                <UiButton @click="appendValue('+')">+</UiButton>

                <UiButton class="col-span-2" @click="clear">C</UiButton>
                <UiButton class="col-span-2" @click="calculateResult">=</UiButton>

            </div>
        </div>
    </main>
</template>    

<script lang="ts" setup>
import { ref } from "vue";

    const value = ref<string>("");
    
    function appendValue(data: string)
    {
        value.value += data;
    }

    function clear()
    {
        value.value = "";
    }

    function calculateResult()
    {
        try{
            value.value = eval(value.value).toString();
        }
        catch(e)
        {
            value.value = "Error";
        }
    }
</script>