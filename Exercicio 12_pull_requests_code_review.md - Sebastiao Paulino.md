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

## 4.	Boas práticas. Liste cinco boas práticas de code review — pelo menos duas para quem revisa e duas para quem abre o PR.


## 5.	Fork. Faça um fork de um repositório público, crie uma branch com uma pequena melhoria (ex.: corrigir um typo no README) e abra um PR para o repositório original. Envie o link (não é necessário que seja aceito).



## 6.	Estratégias de merge. Explique a diferença entre "merge commit", "squash and merge" e "rebase and merge", e diga em que situação usaria cada um.



