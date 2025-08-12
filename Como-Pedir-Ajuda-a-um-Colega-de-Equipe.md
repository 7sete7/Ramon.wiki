# 📚 Como Pedir Ajuda a um Colega de Equipe

Quando precisar de ajuda com uma dúvida ou tarefa, é importante fornecer contexto suficiente para que seu colega consiga entender e responder rapidamente.<br>
Seguir estas orientações ajuda a economizar tempo e evita trocas desnecessárias de mensagens.

---

## 🗝️ Pontos-chave a incluir no pedido

1. **Projeto/Repositório**
   Informe em qual projeto ou produto você está trabalhando.

2. **Tarefa ou Issue**
   Diga qual tarefa específica ou issue está em andamento (se possível, inclua link para a issue ou ticket).

3. **Objetivo**
   Explique rapidamente o que você está tentando alcançar.

4. **O que já foi tentado**
   Liste as abordagens, testes ou pesquisas que você já realizou para resolver.

5. **Problema encontrado**
   Descreva claramente onde está o bloqueio ou erro.
   Inclua mensagens de erro, logs ou prints relevantes.

6. **Arquivo**
   Indique qual branch e arquivo específico está relacionado.
   Links diretos para o código ajudam muito.

7. **Urgência/Prazo**
   Se houver um prazo ou impacto no andamento do trabalho, mencione.

---

## 💬 Exemplos de pedidos bem estruturados

### Exemplo 1 — Dúvida sobre implementação

> **Projeto:** Site da Foxter<br>
  **Tarefa:** [link.pro.hub.com](#)<br>
  **Objetivo:** Permitir filtragem por distância de shoppings<br>
  **O que já tentei:** Implementei a função de filtragem usando o hook `useShoppingDistance`, mas o retorno não está atualizando a lista.<br>
  **Problema:** A lista não reage à mudança de estado; suspeito de problema no `useEffect`.<br>
  **Arquivo:** https://github.com/konecty/site/minha-branch/arquivo.ts#linha-32<br>
  **Prazo:** Preciso resolver até o final do dia senão o Marcus vai me pegar

---

### 2️⃣ Erro técnico com print

> Boa tarde, estou trabalhando no projeto **API de Pagamentos** e preciso de uma ajuda com a integração do gateway XYZ.<br>
> Eu preciso corrigir a comunicação para permitir que pagamentos via cartão sejam processados normalmente.<br><br>
> Já tentei ajustar as credenciais e refiz toda a configuração de webhooks, mas ainda assim estou recebendo um `400 Bad Request` com a mensagem "Invalid card token". Segue o print do erro:<br>
>
> ```
> Error: Invalid card token
> at processPayment (payments.js:45)
> ```
>
> O erro tá estorando bem aqui https://github.com/konecty/site/minha-branch/arquivo.ts#linha-32<br>

---

### 3️⃣ Pedido de opinião

> Opa, preciso de uma segunda opinião sobre esse sistema que fiz para o **Gerador de relatórios**.
> A ideia é processar os dados em uma stream mágica para diminuir o uso de memória, mas acho que pode ter ficado muito complexo para ler.<br>
> https://github.com/konecty/site/minha-branch/arquivo.ts#linha-32 <br>
> 
> Se alguém puder dar uma olhada e me passar um feedback até sexta-feira, consigo consolidar e ajustar no protótipo final a tempo do envio para aprovação.

---

## ✅ Dicas Rápidas

* Use **mensagens claras e objetivas** — pense que seu colega pode não estar imerso no mesmo contexto que você.
* **Links diretos** economizam tempo (para código, protótipos, issues).
* Se possível, **adicione prints** para mostrar o problema.
* Evite mensagens como "Está com um minuto?" ou "Preciso de ajuda" sem contexto.

-----

### 📖 Template para copiar e colar

```
📁 **Projeto:** [Nome do projeto/produto]

📝 **Tarefa/Issue:**  [Descreva a tarefa ou issue]  [Link para issue/ticket/PR]

🎯 **Objetivo:** [Explique o que você quer alcançar]

🧪 **O que já tentei:** [Liste brevemente as tentativas e pesquisas realizadas]

⚠️ **Problema:**  [Descreva o erro ou bloqueio encontrado] [Inclua logs, prints ou mensagens de erro relevantes]

🔗 **Arquivo:**  [Link para branch, arquivo, commit]

⏳ **Prazo:** [Caso o problema precise de ajuda imediata, indique]
```
