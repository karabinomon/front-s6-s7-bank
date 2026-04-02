# Consumindo a BrasilAPI com Vue.js + Axios (Options API)
Registro das Semanas 6 e 7 de Programação Front-end

Baseado no registro da semana 6 de mobile: [https://karabinomon.github.io/mobile-s6-registro-passo-a-passo/](https://karabinomon.github.io/mobile-s6-registro-passo-a-passo/)

Guia passo a passo para replicar em uma aplicação web Vue.js o comportamento do app Android que busca informações de bancos pela [BrasilAPI](https://brasilapi.com.br).

---

## Comparativo entre as tecnologias

| Android (Kotlin) | Vue.js (Options API) |
|---|---|
| `lifecycleScope.launch {}` | `mounted()` |
| `HttpClient` (Ktor) | `axios` |
| `suspend fun buscarDados()` | `methods: { async buscarDados() }` |
| `EditText` | `<input v-model="...">` |
| `TextView` | `{{ variavel }}` |

---

## Pré-requisitos

- Node.js instalado
- Vue CLI ou Vite configurado
- Projeto Vue.js criado

---

## Passo 1 — Instalar o Axios

No terminal, dentro da pasta do seu projeto Vue, instale a lib Axios:

```bash
npm install axios
```

O Axios é o equivalente ao `HttpClient` do Ktor no Android — ele é responsável por realizar as requisições HTTP.

---

## Passo 2 — Criar o componente

Crie o arquivo `src/components/BuscaBanco.vue`. Esse componente será o equivalente à `MainActivity` do Android.

---

## Passo 3 — Estruturar o template (`<template>`)

O `<template>` é o equivalente ao arquivo `activity_main.xml` — define a interface visual do componente.

```html
<template>
  <div>
    <input
      v-model="codigoBanco"
      type="number"
      placeholder="Digite o código do banco"
    />

    <button @click="buscarDadosNoClick">Buscar Banco</button>

    <p>{{ informacaoBanco }}</p>
  </div>
</template>
```

### O que cada parte faz:

- **`v-model="codigoBanco"`** — equivalente ao `buscarEditText`: vincula o valor do input à variável `codigoBanco` em tempo real.
- **`@click="buscarDadosNoClick"`** — equivalente ao `buscarBancoButton.setOnClickListener(::buscarDadosNoClick)`: chama o método ao clicar no botão.
- **`{{ informacaoBanco }}`** — equivalente ao `informacaoBancoTextView`: exibe o texto na tela de forma reativa.

---

## Passo 4 — Definir os dados (`data`)

Dentro de `<script>`, declare as variáveis reativas no `data()`. Elas equivalem aos atributos `private lateinit var` declarados na `MainActivity`.

```js
data() {
  return {
    codigoBanco: '',        // equivalente ao buscarEditText
    informacaoBanco: ''     // equivalente ao informacaoBancoTextView
  }
}
```

---

## Passo 5 — Criar os métodos (`methods`)

Os métodos equivalem às funções `buscarDadosNoClick` e `buscarDados` da `MainActivity`.

```js
methods: {
  // Equivalente a: buscarDadosNoClick(view: View)
  async buscarDadosNoClick() {
    await this.buscarDados(this.codigoBanco)
  },

  // Equivalente a: suspend fun buscarDados(bankCode: Int = 1)
  async buscarDados(bankCode = 1) {
    const response = await axios.get(
      `https://brasilapi.com.br/api/banks/v1/${bankCode}`
    )
    this.informacaoBanco = response.data.fullName
  }
}
```

### Diferenças importantes:

- Em Kotlin, `suspend fun` permite que a função seja pausada e retomada sem bloquear a thread. Em JavaScript, o equivalente é `async/await`.
- Em Kotlin, `lifecycleScope.launch {}` inicia uma coroutine. Em JS, basta chamar `await` diretamente dentro de um método `async`.
- Em Kotlin, `response.getString("fullName")` acessa o JSON manualmente. Com Axios, `response.data` já é um objeto JavaScript parseado automaticamente.

---

## Passo 6 — Chamar `buscarDados` ao montar o componente (`mounted`)

O `mounted()` é o equivalente ao `lifecycleScope.launch { buscarDados() }` dentro do `onCreate`. Ele é executado assim que o componente é renderizado na tela.

```js
async mounted() {
  // Equivalente a: lifecycleScope.launch { buscarDados() }
  await this.buscarDados()
}
```

---

## Passo 7 — Importar o Axios no componente

No topo do `<script>`, importe o Axios:

```js
import axios from 'axios'
```

---

## Código completo do componente

```vue
<template>
  <div>
    <input
      v-model="codigoBanco"
      type="number"
      placeholder="Digite o código do banco"
    />

    <button @click="buscarDadosNoClick">Buscar Banco</button>

    <p>{{ informacaoBanco }}</p>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'BuscaBanco',

  data() {
    return {
      codigoBanco: '',      // equivalente ao buscarEditText
      informacaoBanco: ''   // equivalente ao informacaoBancoTextView
    }
  },

  // Equivalente ao lifecycleScope.launch { buscarDados() } no onCreate
  async mounted() {
    await this.buscarDados()
  },

  methods: {
    // Equivalente a: buscarDadosNoClick(view: View)
    async buscarDadosNoClick() {
      await this.buscarDados(this.codigoBanco)
    },

    // Equivalente a: suspend fun buscarDados(bankCode: Int = 1)
    async buscarDados(bankCode = 1) {
      const response = await axios.get(
        `https://brasilapi.com.br/api/banks/v1/${bankCode}`
      )
      this.informacaoBanco = response.data.fullName
    }
  }
}
</script>
```

---

## Passo 8 — Usar o componente no App.vue

Registre e utilize o componente em `src/App.vue`:

```vue
<template>
  <BuscaBanco />
</template>

<script>
import BuscaBanco from './components/BuscaBanco.vue'

export default {
  components: {
    BuscaBanco
  }
}
</script>
```

---

## Resultado esperado

Ao rodar a aplicação com `npm run dev`:

1. O componente é montado e **automaticamente busca os dados do banco de código 1** (Banco do Brasil), exibindo o nome completo na tela.
2. O usuário pode digitar outro código no input e clicar em **"Buscar Banco"** para atualizar as informações exibidas.

---

## Resumo do paralelo Android → Vue.js

| Conceito Android | Equivalente Vue.js (Options API) |
|---|---|
| `onCreate()` | `mounted()` |
| `lifecycleScope.launch {}` | `async mounted()` + `await` |
| `suspend fun` | `async function` |
| `HttpClient` + Ktor | `axios` |
| `findViewById` | `v-model` / `{{ }}` |
| `textView.text = ...` | `this.variavel = ...` |
| `editText.text.toString()` | `this.codigoBanco` (via `v-model`) |
