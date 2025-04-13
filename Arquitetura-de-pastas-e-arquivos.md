_Este documento está em desenvolvimento._

---

Este documento descreve a organização de pastas e arquivos do projeto, seguindo as convenções do Next.js com algumas adaptações para melhor manutenibilidade.

## 📂 Estrutura de pastas e arquivos

```
├── public/
    └── folder/
        └── file-name.svg
├── src/
    ├── actions/
    │   ├── folder/
    │   │   └── action-name.ts
    │   └── action-name.ts
    ├── app/
    │   ├── (wrapper)/
    │   │   ├── layout.tsx
    │   │   └── page/
    │   │       └── page.tsx
    │   ├── route-name/
    │   │   └── page.tsx
    │   ├── icon.png
    │   ├── layout.tsx
    │   ├── not-found.tsx
    │   └── opengraph-image.jpg
    ├── components/
    │   ├── ui/
    │   │   └── component-name.tsx
    │   ├── global/
    │   │   ├── folder/
    │   │   │   └── component-name.tsx
    │   │   └── component-name.tsx
    │   └── utility/
    │       └── component-name.tsx
    ├── config/
    │   └── config-file.ts
    ├── constants/
    │   └── constant-file.ts
    ├── helpers/
    │   └── helper-function.ts
    ├── http/
    │   ├── folder/
    │   │   └── http-function.ts
    │   └── http-function.ts
    ├── lib/
    │   ├── api.ts
    │   └── fonts.ts
    ├── styles/
    │   └── globals.css
    ├── types/
    │   └── type.d.ts
    └── middleware.ts
```

## 📂 Detalhamento das pastas e arquivos

### `public/`
Armazena arquivos estáticos acessíveis publicamente como imagens, ícones, etc.

### `src/actions/`
Contém Server Actions do Next.js executadas no lado do servidor.

### `src/app/`
Estrutura de roteamento baseado no sistema de arquivos (App Router):

### `src/config/`
Arquivos de configuração global:
- Configurações de tema
- Variáveis de ambiente validadas
- Configurações de features

### `src/constants/`
Valores imutáveis utilizados globalmente:
- Chaves de localStorage
- Valores mínimos/máximos
- Enums compartilhados
- Textos estáticos

### `src/helpers/`
Funções utilitárias globais:
- Formatação de dados
- Normalização de strings
- Cálculos reutilizáveis
- Validações comuns

### `src/http/`
Configuração de clientes HTTP e chamadas API:
- Instância do Axios/Fetch
- Tipagens de endpoints
- Interceptores
- Serviços API organizados por domínio

### `src/lib/`
Configurações e wrappers de bibliotecas:
- Inicialização de analytics
- Configurações de UI libraries
- Hooks customizados de libs

### `src/types/`
Tipagens TypeScript globais:
- Tipos de dados da aplicação
- Props de componentes compartilhados
- Tipos de retorno de API

### `src/utils/`
Utilitários diversos:
- Dados mock para desenvolvimento;
- Funções de geração de dados;
- Test helpers;
- Scripts utilitários.


## 🏷 Convenções Importantes

1. Nomes de de paastas e arquivos em `kebab-case`;
2. Pastas de rotas em português;
3. Nome dos componentes em `PascalCase`;
4. Tipos compartilhados sempre em `src/types/`