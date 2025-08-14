

# 📘 Diretrizes de Escrita de Código – Konecty

Na Konecty **não há obrigatoriedade de seguir um paradigma específico de programação**.
O requisito fundamental é manter **consistência no estilo e padrões adotados dentro de cada repositório**.

O **foco principal** do desenvolvedor deve ser **simplificação e legibilidade**, garantindo que qualquer membro da equipe possa compreender, revisar e manter o código sem esforço excessivo.

O uso de **Inteligência Artificial para geração de código é encorajado**, desde que o resultado seja **criteriosamente revisado** para assegurar qualidade, clareza e aderência aos padrões internos.

---

## 📑 Sumário

1. [Boas Práticas](#boas-práticas)\
   1.1 [KISS](#kiss)\
   1.2 [DRY](#dry)\
   1.3 [Nomes Descritivos](#nomes-descritivos)\
   1.4 [Tratamento Consistente de Erros](#tratamento-consistente-de-erros)\
2. [Estratégias](#estratégias)\
   2.1 [Early Return](#early-return)\
3. [O que evitar](#o-que-evitar)\
   3.1 [Logs de Debug no Código](#logs-de-debug-no-código)\
   3.2 [Funções Muito Grandes](#funções-muito-grandes)\
   3.3 [Valores Mágicos](#valores-mágicos)

---

## 📂 Boas Práticas

### KISS

> **Keep It Simple, Stupid** – Prefira código simples e fácil de entender.

**Errado:**

```js
const ativos = clientes.reduce((acc, c) => {
  if (c.status === 'ativo') {
    acc.push({ nome: c.nome.toUpperCase(), id: c.id });
  }
  return acc;
}, []).sort((a, b) => a.nome.localeCompare(b.nome));
```

**Certo:**

```js
const ativos = clientes
  .filter(c => c.status === 'ativo')
  .map(c => ({ nome: c.nome.toUpperCase(), id: c.id }))
  .sort((a, b) => a.nome.localeCompare(b.nome));
```

---

### DRY

> **Don’t Repeat Yourself** – Reutilize funções e constantes para evitar repetição.

**Errado:**

```js
const precoComDesconto = preco - (preco * 0.1);
// ...
const precoComDesconto2 = preco - (preco * 0.1);
```

**Certo:**

```js
const DESCONTO_PADRAO = 0.1;

function aplicarDesconto(preco) {
  return preco - (preco * DESCONTO_PADRAO);
}

const precoComDesconto = aplicarDesconto(preco);
const precoComDesconto2 = aplicarDesconto(preco);
```

---

### Nomes Descritivos

> Variáveis, funções e classes devem indicar claramente seu propósito.

**Errado:**

```js
let x = 10;
function calc(a, b) { return a * b; }
```

**Certo:**

```js
let quantidadeItens = 10;
function calcularTotal(precoUnitario, quantidade) {
  return precoUnitario * quantidade;
}
```

---

### Tratamento Consistente de Erros

> Sempre prever e lidar com possíveis falhas.

**Errado:**

```js
const dados = JSON.parse(resposta);
```

**Certo:**

```js
let dados;
try {
  dados = JSON.parse(resposta);
} catch (e) {
  console.error("Erro ao processar resposta:", e);
  return;
}
```

---

## 🎯 Estratégias

### Early Return

> Retorne cedo para evitar aninhamento excessivo.

**Errado:**

```js
function processarPedido(pedido) {
  if (pedido) {
    if (pedido.status === 'pago') {
      if (pedido.itens && pedido.itens.length > 0) {
        enviarParaEntrega(pedido);
      }
    }
  }
}
```

**Certo:**

```js
function processarPedido(pedido) {
  if (!pedido || pedido.status !== 'pago' || !pedido.itens?.length) return;
  enviarParaEntrega(pedido);
}
```

---

## 🚫 O que evitar

### Logs de Debug no Código

> Não deixe logs de debug permanentes no código-fonte. Utilize o logger do projeto.

**Errado:**

```js
console.log("Entrou na função X");
```

**Certo:**

```js
logger.debug("Entrou na função X"); // Apenas se necessário e controlado por nível de log
```

---

### Funções Muito Grandes

> Funções acima de \~50 linhas tendem a ser difíceis de entender e manter. Divida blocos de códigos em funções.

**Errado:**

```js
function processarArquivo() {
  // 200 linhas de lógica misturando leitura, validação, cálculo e salvamento
}
```

**Certo:**

```js
function processarArquivo() {
  const dados = lerArquivo();
  const dadosValidados = validar(dados);
  const resultado = calcular(dadosValidados);
  salvar(resultado);
}
```

---

### Valores Mágicos

> Evite valores fixos sem significado explícito. Adicione um nome ao valor.

**Errado:**

```js
if (status === 3) { /* ... */ }
```

**Certo:**

```js
const STATUS_CONCLUIDO = 3;
if (status === STATUS_CONCLUIDO) { /* ... */ }
```
