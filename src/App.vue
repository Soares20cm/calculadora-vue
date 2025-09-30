<script setup>
import { ref, computed } from 'vue';

// --- Estado Reativo ---
// Os valores são inicializados, tornando-se reativos com ref()
const numero1 = ref(0);
const numero2 = ref(0);
const operacao = ref('+'); // Inicializa com Adição

// --- Resultado Calculado (Reatividade Automática) ---
/**
 * A propriedade 'computed' garante que o resultado seja recalculado
 * *sempre* que 'numero1', 'numero2' ou 'operacao' mudar.
 */
const resultado = computed(() => {
  const n1 = parseFloat(numero1.value);
  const n2 = parseFloat(numero2.value);

  // Validação básica
  if (isNaN(n1) || isNaN(n2)) {
    return 'Erro: Insira números válidos';
  }

  // Lógica da Operação
  switch (operacao.value) {
    case '+':
      return (n1 + n2).toFixed(2);
    case '-':
      return (n1 - n2).toFixed(2);
    case '*':
      return (n1 * n2).toFixed(2);
    case '/':
      // Evita divisão por zero
      if (n2 === 0) {
        return 'Divisão por zero!';
      }
      return (n1 / n2).toFixed(2);
    default:
      return 'Operação Inválida';
  }
});
</script>

<template>
  <div class="calculator-container">
    <h1>Calculadora Aritmética Vue.js</h1>

    <div class="input-group">
      <label for="num1">Primeiro Número:</label>
      <input type="number" id="num1" v-model.number="numero1" step="any" placeholder="Ex: 10" />
    </div>

    <div class="input-group operation-select">
      <label for="operation">Operação:</label>
      <select id="operation" v-model="operacao">
        <option value="+">Adição (+)</option>
        <option value="-">Subtração (-)</option>
        <option value="*">Multiplicação (*)</option>
        <option value="/">Divisão (/)</option>
      </select>
    </div>

    <div class="input-group">
      <label for="num2">Segundo Número:</label>
      <input type="number" id="num2" v-model.number="numero2" step="any" placeholder="Ex: 5" />
    </div>
    
    <div class="result-display">
      <h2>Resultado:</h2>
      <p class="result">{{ resultado }}</p>
    </div>
  </div>
</template>

<style scoped>
.calculator-container {
  max-width: 400px;
  margin: 50px auto;
  padding: 25px;
  border: 1px solid #e0e0e0;
  border-radius: 10px;
  box-shadow: 0 6px 12px rgba(243, 24, 24, 0.1);
  font-family: Arial, sans-serif;
}
h1 {
  text-align: center;
  color: #dd229f;
  margin-bottom: 25px;
}
.input-group {
  margin-bottom: 20px;
}
.input-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #dd229f;
}
input[type="number"], select {
  width: 100%;
  padding: 12px;
  border: 4px solid #f76ed9;
  border-radius: 6px;
  box-sizing: border-box;
  font-size: 1em;
}
.operation-select {
  text-align: center;
}
.result-display {
  margin-top: 30px;
  padding: 20px;
  background-color: #ebafe8;
  border-radius: 6px;
  text-align: center;
  border-left: 5px solid #dd229f;
}
.result-display h2 {
    margin-top: 0;
    color: #b841a4;
}
.result {
  font-size: 2.5em;
  font-weight: bold;
  color: #dc52ee;
  margin: 5px 0 0 0;
}
</style>