# 🐳 Desvendando o Dockerfile na Prática

> "Menos 'na minha máquina funciona' e mais containers rodando de verdade."

Este repositório nasceu de uma necessidade real: **entender como o Dockerfile funciona debaixo do capô**. 

Em vez de apenas copiar e colar receitas prontas da internet, o objetivo aqui é colocar a mão na massa, quebrar a cabeça com camadas de build, ajustar imagens base e entender as boas práticas para criar imagens leves, eficientes e consistentes.

---

## 🎯 O que estou praticando aqui

- [x] **Compreensão das instruções principais:** `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE` e `CMD` vs `ENTRYPOINT`.
- [x] **Otimização de camadas:** Entender como a ordem dos comandos afeta o cache do Docker e a velocidade do build.
- [x] **Redução de tamanho de imagem:** Testar imagens mais enxutas (como Alpine ou versões Slim) e evitar empacotar arquivos desnecessários.
- [x] **Boas práticas com `.dockerignore`:** Garantir que dependências locais e arquivos temporários fiquem fora da imagem.
- [x] **Multi-stage builds:** Separar o ambiente de compilação do ambiente final de execução.

---

## 🛠️ Tecnologias e Ferramentas

- **Docker**
- **Docker Compose** *(para orquestração simples nos testes)*
- *[/stack: Node.js]*

---
