# 📘 Diretrizes de Uso de IA para Programar – Konecty

**Posicionamento:** Desenvolvedores **devem** usar IA para acelerar a digitação e automatizar tarefas repetitivas. **O pensamento, o planejamento e as decisões técnicas são responsabilidade do desenvolvedor.**

> **Regra de ouro:** **Código gerado por IA sem revisão humana é estritamente proibido.**

---

## 🎯 Princípios

1. **IA como acelerador, não como arquiteto**
   Use a IA para escrever trechos, esboçar testes e refatorar, mas **o design e as escolhas de solução** são do desenvolvedor.

2. **Planeje antes de pedir código**
   Defina objetivo, entradas/saídas, restrições e critérios de aceite **antes** de acionar a IA.

3. **Itere em blocos pequenos**
   Solicite mudanças **pequenas, isoladas e testáveis**. Evite respostas gigantes ou multifuncionais.

4. **Revisão humana obrigatória**
   Todo código originado pela IA deve ser **lido, entendido, ajustado e testado** pelo autor antes de ir para review.

---

## 🛣️ Passo a passo recomendado

1. **Identificar o problema**
   Descreva o contexto, o comportamento atual e o desejado; liste inputs/outputs e restrições (performance, segurança, compatibilidade).

2. **Imaginar a solução**
   Rascunhe um **plano de alto nível** (diagramas simples ou bullets) e defina **critérios de aceite** observáveis.

3. **Dividir por domínio em blocos de tarefas**
   Separe por áreas (ex.: `estoque`, `faturamento`, `autenticação`) e em **blocos pequenos** (funções/classes/refactors específicos) com escopos claros.

4. **Pedir o código à IA por bloco**
   Para cada bloco, informe: objetivo, arquivo/trecho alvo, assinatura esperada, exemplos de I/O, constraints, padrão de estilo.

5. **Analisar a resposta**
   Verifique **aderência ao plano**, legibilidade, complexidade, efeitos colaterais, segurança e compatibilidade. **Peça para a IA explicar ou simplificar o código** se não entender.

6. **Testar**
   Gere testes com a IA se desejar, **mas revise**: cobertura de casos felizes/erros, bordas e regressões. Rode linters/formatters.

7. **Integrar e documentar**
   Integre pequenas mudanças por vez, atualize docs se necessário e **descreva no PR**: problema, plano, blocos, decisões e riscos.

---

## 🧠 Boas práticas de prompt (resumo)

* **Contexto mínimo necessário:** forneça arquivo/trecho, versão do runtime e dependências relevantes.
* **Escopo explícito:** “apenas refatore a função X”, “não adicione libs”, “mantenha a API pública”.
* **Formato de saída:** peça diffs ou função isolada com assinatura definida.
* **Critérios de aceite:** descreva comportamentos esperados e limites (complexidade, tempo, memória).
* **Validação:** peça uma explicação curta do raciocínio e uma checklist do que foi alterado.
* **Testes:** solicite casos unitários e de erro; valide e ajuste manualmente.

---

## 🚫 Práticas proibidas

* **Usar código da IA sem leitura e revisão humana.**
* Usar a IA para definir arquitetura/contratos **sem validação técnica explícita** do desenvolvedor.
* Enviar **dados sensíveis** (chaves, credenciais, PII) a modelos de IA.
* Introduzir bibliotecas/serviços **fora dos padrões do repositório** sem aprovação.
* Comitar código que você **não entende** ou não conseguiria explicar em review.

---

## 🧩 Exemplo de fluxo enxuto (realista)

**Problema:** preciso buscar um contato por qualquer identificador fornecido.  
**Plano:** criar uma função que receba o identificador, decida como buscá-lo, valide e retorne o contato

Prompt: Me ajude a criar uma função fetchContactBy({ email, phone, code, id }): Contact, onde cada parâmetro é opcional mas pelo menos um deve ser fornecido. A função deve: validar o input, montar um filtro para o mongodb, buscar na collection data.Contact e retornar o primeiro contato encontrado ou undefined. Implemente também um cache para o input, que seja mantido por 24h.

> Veja que o dev aqui tem o esforço de "criar" o comportamento, a IA apenas digita o código.

---

### Nota final

A IA é um **par de mãos veloz**. A cabeça continua sendo a sua. Planeje, divida, peça, **revise** e entregue com qualidade.
