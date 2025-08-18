# 🪲 Guia prático - Como se aproximar e corrigir bugs desconhecidos

📑 Sumário

Coleta de informações -> Criação de ideias (hipóteses iniciais) -> Reprodução do erro -> Isolamento do problema -> \
Testar hipóteses -> Correção mínima -> validação -> Revisão -> Comunicar e encerrar


## Passo a passo

1. **Coleta de informações**\
   Leia o relato, analise logs/prints e, se faltar algo, pergunte ao responsável. Registre ambiente, versão, passos conhecidos e impacto.

2. **Criação de ideias**\
   Pergunte a si mesmo:

   * Qual é o problema específico?
   * O que deveria acontecer?
   * Quais acessos/dados preciso para reproduzir?
     
    > Se não souber responder, volte ao passo 1.

3. **Reprodução do erro**\
   Reproduza localmente ou em dev. Sem reprodução não há correção confiável.

4. **Isolamento do problema**\
   Reduza o escopo até o caso mínimo que reproduz o bug. Comente código, simplifique dados, desligue integrações.

5. **Testar hipóteses**\
   Liste as causas mais prováveis e valide uma por vez. Use logs temporários, métricas, breakpoints, etc.

6. **Correção mínima**\
   Faça a menor mudança possível para resolver a causa raiz. Faça commits descritivos.

7. **Validação**\
   Cubra com testes unitários. Verifique critérios de aceite.

8. **Revisão**\
   Abra PR pequeno, explique problema/solução e riscos.

9. **Comunicar e encerrar**\
    Atualize o ticket e avise através dos grupos. Se necessário, explique o problema.

---

## Dicas rápidas

* Se não avançar em 1h, peça ajuda com evidências coletadas.
* Use IA para gerar hipóteses/testes, mas **sempre revise**.
* Evite soluções grandes sem reprodução mínima.

