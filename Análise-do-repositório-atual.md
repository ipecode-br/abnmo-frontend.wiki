_Este documento está em desenvolvimento._

---

Esta análise irá levantar alguns pontos de atenção e sugestões de melhorias que devem ser avaliadas pela equipe em conjunto. Após um consenso, deverá ser elaborada a documentação técnica da aplicação.

---

## 1. Gerenciador de pacotes

Atualmente há dois arquivos `*-lock`, sendo um gerado pelo `npm` e outro pelo `pnpm`. É importante que todos utilizem o mesmo gerenciador.

Sugestão: utilizar o `npm`.
Motivo: embora seja mais lento, é o pacote mais estável.