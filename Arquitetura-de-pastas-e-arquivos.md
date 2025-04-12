_Este documento está em desenvolvimento._

---

Este documento descreve a organização de pastas e arquivos do projeto, seguindo as convenções do Next.js com algumas adaptações para melhor manutenibilidade.

## 📂 Detalhamento das Pastas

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