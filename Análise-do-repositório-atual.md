_Este documento está em desenvolvimento._

---

Esta análise irá levantar alguns pontos de atenção e sugestões de melhorias que devem ser avaliadas pela equipe em conjunto. Após um consenso, deverá ser elaborada a documentação técnica da aplicação.

---

## 1. Gerenciador de pacotes

Atualmente há dois arquivos `*-lock`, sendo um gerado pelo `npm` e outro pelo `pnpm`. É importante que todos utilizem o mesmo gerenciador.

### Sugestão
Utilizar o `npm`. Embora seja mais lento que o `pnpm` ou `yarn`, é o pacote mais estável e com maior compatibilidade, já que é o pacote padrão do `Node`.

## 2. Nome das rotas

As rotas da aplicação possuem nomes em inglês e português. Não sendo uma boa prática, pois tira a semântica e torna a lógica das rotas confusa.

Por exemplo:
```
/login
/register
/triagem/form/laudo-medico
/triage/form/rede-apoio
```

### Sugestão
Se o sistema será focado apenas no território nacional, sugiro padronizar o nome de todas as rotas em português. Exemplo:
```
/login  <- o termo já é amplamente compreendido e absorvido no idioma, então podemos manter
/cadastro ou /cadastrar
/triagem/laudo-medico
/triagem/rede-de-apoio
```

## 3. Nomenclatura de arquivos e pastas (idioma e estilização)

Os nomes dos arquivos e pastas estão sem padronização. Há itens em português e inglês, com estilo em `PascalCase`, outros em `kebab-case`. É necessário ter um padrão para manter a consistência e evitar confusões.

Um exemplo simples de problema: existir um componente de botão com o nome `button.tsx` e outro `botao.tsx`. Ao importar o componente `<Button />`, qual arquivo será ser referenciado?

### Sugestão

**Idioma**: nomes em `inglês` dos componentes. Atualmente é a prática comum do mercado, além de ser o idioma "universal" de tecnologia. Então serve como experiência para se acostumar com este padrão.

**Estilização**: adotar o padrão `kebab-case`. Ambientes como `Linux` e `MacOS` são `case-insensitive`, ou seja, o sistema não faz distinção entre letras maiúsculas e minúsculas. Logo um arquivo chamado `Button.tsx` e `button.tsx` será interpretado como o mesmo arquivo, gerando conflitos. O próprio `Git` é executado em ambiente `Linux`, ele mesmo não irá detectar mudanças de nomear um arquivo `Nome.tsx` para `nome.tsx`.