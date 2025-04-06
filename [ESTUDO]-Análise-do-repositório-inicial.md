_Este documento está em desenvolvimento._

---

Esta análise irá levantar alguns pontos de atenção e sugestões de melhorias que devem ser avaliadas pela equipe em conjunto. O objetivo principal é criar um ambiente de desenvolvimento agradável para a equipe, tornando o processo mais fluído e organizado.

Após um consenso, deverá ser elaborada a documentação técnica da aplicação.

Toda sugestão será bem-vinda, assim como eu (Juliano) estarei à disposição para quaisquer dúvidas.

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
/login  <- o termo já é amplamente compreendido e absorvido no idioma, então pode ser mantido
/cadastro ou /cadastrar
/triagem/laudo-medico
/triagem/rede-de-apoio
```

## 3. Nomenclatura de arquivos e pastas (idioma e estilização)

Os nomes dos arquivos e pastas estão sem padronização. Há itens em português e inglês, com estilo em `PascalCase`, outros em `kebab-case`. É necessário ter um padrão para manter a consistência e evitar confusões.

Um exemplo simples de problema: existir um componente de botão com o nome `button.tsx` e outro `botao.tsx`. Ao importar o componente `<Button />`, qual arquivo será ser referenciado?

### Sugestão

**Idioma**: nomes dos componentes em `inglês`. Atualmente é a prática comum do mercado, além de ser o idioma "universal" de tecnologia. Então serve como experiência para se acostumar com este padrão.

**Estilização**: adotar o padrão `kebab-case`. Ambientes como `Linux` e `MacOS` são `case-insensitive`, ou seja, o sistema não faz distinção entre letras maiúsculas e minúsculas. Logo um arquivo chamado `Button.tsx` e `button.tsx` será interpretado como o mesmo arquivo, gerando conflitos. O próprio `Git`, que é executado em ambiente `Linux`, não detecta mudanças ao nomear um arquivo `Nome.tsx` para `nome.tsx`.

## 4. Organização de arquivos e pastas

Há uma distribuição grande referente aos locais onde é colocado cada arquivo. Alguns exemplos:
- Componentes considerados de `UI` salvos em pastas próprias, enquanto outros com a mesma proposta estão em uma pasta global `/ui`;
- Componentes redundantes salvos em pastas diferentes, exemplo: `components/Button/Button.tsx` e `/components/ui/button.tsx`;
- Arquivos de layout sendo colocados dentro da rota da página (padrão do Next.js) e outros em `/components`;
- E assim por diante...

Além disso, há uma tentativa de aplicar o padrão de `Feature Architecture`. Embora sendo muito utilizado em projetos `React`, ele acaba gerando muito mais arquivos do que o necessário. Também cria uma distância entre o local onde o arquivo é salvo e onde é utilizado, uma vez que é necessário gerar um arquivo `/route-name/page.tsx` para renderizar uma página com o `Next.js`. Utilizar a `Feature Architecture` é gerar complexidade desnecessária.

Por exemplo, no modelo atual, a página de `login` é organizada dessa forma:
```
├── app/
│   └── (auth)/
│       └── login/
│           └── page.tsx
├── features/
│   └── screens/
│       └── Login/
│           ├── Components/
│           ├── Login.tsx
│           └── LoginProps.tsx
```
Sendo que podemos reduzir e simplificar essa forma:
```
├── app/
│   └── (auth)/
│       └── login/
│           ├── _components/
│           └── page.tsx
```
Com isso, o resultado é um número menor de arquivos, localizados próximos de onde são utilizados, facilitando a lógica de procurá-los quando for necessária uma manutenção deles. E perceba que um exemplo simples já reduz em quase 50% o número de arquivos. Escale isso para uma aplicação com diversas funcionalidades.

### Sugestão

Utilizar a própria estrutura fornecida pelo `Next.js`, mantendo o padrão da sua própria documentação, afinal é um dos principais motivos de se utilizar um framework.

## 5. Uso de `barrel files`

`Barrel files` são arquivos que re-exportam outros arquivos e são úteis para centralizar a importação a partir de um ponto. Porém, isso tem alguns custos e brechas:
1. Aumenta consideravelmente tempo de `build`, pois ao importar apenas `um` componente re-exportado de um `barrel file`, todos os outros componentes são importados também, mesmo que não sejam utilizados. Exemplo: 
```js
// barrel-file.js
export const Componente1
export const Componente2
export const Componente3

// page-file.js
import { Componente1 } from "barrel-file.js" 
```
> Mesmo o `page-file.js` importando apenas o `Componente1`, os outros dois também serão importados.

2. Não há nada que impeça outra pessoa de importar o componente diretamente do seu arquivo de origem ao invés do `barrel-file`. A garantia será da pessoa que aprovará esse código, o que acaba abrindo brechas.

### Sugestão

Manter apenas um ponto de origem do componente: ele próprio. E, se necessário, criar `alias` segmentados, como: `@components`, `@hooks`, e afins.

## 6. `Commit`

O projeto atual possui `commits` em português e inglês, além de não possuir um padrão estabelecido.

### Sugestão

Aplicar o padrão de [`Conventional Commits`](https://www.conventionalcommits.org/en/v1.0.0/), tornando padrão o idioma `inglês`. Assim o projeto se alinha com o que é praticado no mercado e serve de experiência para toda a equipe.

Em relação ao idioma, não há necessidade de fluência ou preocupação do seu nível. Quando tiver dúvidas, basta usar o Google Tradutor ou solicitar ajuda. Não será avaliado (e nem deverá ser) o nível de inglês de ninguém da equipe.

## 7. `Pull Request`

Não há um `template` indicando quais campos e informações devem conter na mensagem de `Pull Request`. Portanto, será criado e aplicado automaticamente ao abrir uma nova `Pull Request`. A documentação sobre este assunto está [aqui](https://github.com/ipecode-br/abnmo-frontend/wiki/Pull-Request).