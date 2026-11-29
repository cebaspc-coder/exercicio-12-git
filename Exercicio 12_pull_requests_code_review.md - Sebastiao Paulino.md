**Curso:** Tecnologia em Rede de Computadores — 2º Período  
**Disciplina:** Técnicas de Versionamento de Código  
**Aluno:** Sebastião Paulino da Costa  
**Matrícula:** 20261164050029  
**Professor(a):** Pedro Victor Andrade Alves  

# Exercícios — Aula 12

## 1. Conceito. Explique o que é um Pull Request e porque ele é mais do que apenas um git merge.

Um **Pull Request (PR)** é um mecanismo oferecido por plataformas de hospedagem de código (como GitHub, GitLab e Bitbucket) para propor, discutir e revisar alterações feitas em uma *branch* (ou em um *fork*) antes que elas sejam integradas à *branch* principal do projeto.

Ele é muito mais do que um simples `git merge` pelos seguintes motivos:

* **Revisão de código (Code Review):** Permite que outros desenvolvedores analisem as linhas alteradas, façam comentários específicos, apontem bugs e sugiram melhorias antes da integração definitiva.
* **Discussão e contexto:** Centraliza a conversa sobre o motivo daquela mudança (o que foi feito, por que foi feito e como testar), criando um histórico documentado das decisões técnicas do projeto.
* **Automação e qualidade (CI/CD):** Permite rodar testes automatizados, verificações de estilo (*linters*) e análises de segurança automaticamente a cada novo *commit* enviado ao PR, bloqueando o *merge* caso algo quebre.
* **Controle e governança:** Garante que o código só seja mesclado após receber aprovações obrigatórias (*approvals*) e cumprir regras de proteção da *branch* principal.

Enquanto o `git merge` é apenas o comando técnico que une históricos de *commits*, o Pull Request é um **fluxo completo de colaboração e garantia de qualidade**.


## 2.	PR na prática. Crie uma branch, envie-a ao GitHub e abra um PR com título e descrição seguindo a estrutura "o quê / por quê / como testar". Envie o link do PR.

* **Branch criada:** `docs/adiciona-exercicio-12`
* **Título do PR:** `docs: adiciona resolucao do Exercicio 12 (Pull Requests e Code Review)`
* **Link do PR:** https://github.com/cebaspc-coder/exercicio-12-git/pull/1


## 3.	Review. Peça a um colega (ou use outra conta) para revisar seu PR, ou revise o de alguém. Faça pelo menos um comentário em linha e uma sugestão. Descreva a experiência.

* **Link do PR revisado:** https://github.com/cebaspc-coder/exercicio-12-git/pull/1
* **Ações realizadas:** Na aba *Files changed* do Pull Request, adicionei um comentário em linha na linha R25 e uma sugestão de melhoria na linha R26, submetendo a revisão em seguida.
* **Descrição da experiência:** A revisão em linha torna o feedback técnico muito mais objetivo e contextualizado, pois aponta exatamente a linha que precisa de ajuste e permite sugerir melhorias antes da mesclagem final.

## 4. Boas práticas. Liste cinco boas práticas de code review — pelo menos duas para quem revisa e duas para quem abre o PR.

**Para quem abre o Pull Request (Autor):**
1. **Manter PRs pequenos e focados:** Dividir alterações grandes em PRs menores com um único objetivo facilita a leitura, acelera a revisão e reduz o risco de erros passarem despercebidos.
2. **Escrever descrições claras e fazer auto-revisão antes de abrir:** Explicar *o quê* foi alterado, *por quê* e *como testar*, além de revisar o próprio *diff* antes de solicitar avaliação, poupa tempo dos revisores.

**Para quem revisa o Pull Request (Revisor):**
3. **Criticar o código, nunca a pessoa:** Manter uma comunicação empática, construtiva e objetiva, formulando observações como sugestões ou perguntas (ex.: *"O que acha de extrair esta função?"*) em vez de ordens.
4. **Explicar o "porquê" das sugestões:** Sempre que apontar um problema ou melhoria, justificar o motivo técnico (legibilidade, segurança, desempenho ou padrão do projeto) para gerar aprendizado mútuo.
5. **Priorizar o que realmente importa:** Distinguir bloqueios reais (bugs, falhas de lógica ou segurança) de preferências pessoais menores de estilo (que podem ser automatizadas por *linters*), evitando atrasar desnecessariamente a entrega.


## 5.	Fork. Faça um fork de um repositório público, crie uma branch com uma pequena melhoria (ex.: corrigir um typo no README) e abra um PR para o repositório original. Envie o link (não é necessário que seja aceito).

* **Repositório original:** https://github.com/firstcontributions/first-contributions
* **Fork criado:** https://github.com/cebaspc-coder/first-contributions
* **Branch criada:** `docs/adiciona-sebastiao-paulino`
* **Link do PR aberto:** https://github.com/firstcontributions/first-contributions/pull/129233



## 6. Estratégias de merge. Explique a diferença entre "merge commit", "squash and merge" e "rebase and merge", e diga em que situação usaria cada um.

* **Merge commit:** Preserva todo o histórico original de *commits* da *branch* secundária e cria um novo *commit* adicional de junção (*merge commit*) na *branch* principal para unir as duas linhas do tempo.
  * **Quando usar:** Quando se pretende manter o rastreamento completo e exato de cada etapa de desenvolvimento de uma funcionalidade grande ou de longa duração, preservando o contexto de quando a *branch* foi integrada.

* **Squash and merge:** Agrupa (*esmaga*) todos os *commits* da *branch* do Pull Request em um **único *commit* consolidado** e aplica-o no topo da *branch* principal, descartando os *commits* intermediários no histórico principal.
  * **Quando usar:** Quando a *branch* de trabalho possui muitos *commits* pequenos e desorganizados (como *"wip"*, *"ajusta typo"*, *"correção rápida"*) e o objetivo é manter o histórico da *branch* `main` limpo, legível e com um único *commit* atômico por funcionalidade ou correção.

* **Rebase and merge:** Reaplica cada *commit* individual da *branch* do Pull Request sequencialmente sobre o topo da *branch* principal, reescrevendo os *hashes* dos *commits* para criar um histórico totalmente **linear**, sem gerar um *commit* extra de junção.
  * **Quando usar:** Quando os *commits* da *branch* já estão bem estruturados, atômicos e com mensagens claras, e a equipa deseja um histórico linear limpo (sem bifurcações de *merge commits*) sem perder a granularidade individual de cada *commit*.

