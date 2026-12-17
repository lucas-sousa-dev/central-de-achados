# Central de Achados

Vitrine independente de produtos divulgados por links de afiliados, com foco no Mercado Livre e suporte de cadastro para links da Shopee. Projeto de Lucas Sousa, em evolução.

**Vitrine:** [Central de Achados](https://lucas-sousa-dev.github.io/central-de-achados/)  
**Cadastro:** [Área administrativa](https://lucas-sousa-dev.github.io/central-de-achados/cadastro.html) (requer conta autorizada)  
**Projeto relacionado:** [Central de Notícias / Cria RJ](https://github.com/lucas-sousa-dev/cria-rj)

## Funcionalidades implementadas no código

- Vitrine responsiva, pesquisa por nome, categoria e loja, filtros e links comerciais identificados.
- Catálogo estático em `data/products.json` com 14 produtos do Mercado Livre na revisão de 17/12/2026.
- Consulta complementar à tabela `produtos` no Supabase, filtrando os registros publicados.
- Página administrativa com login por e-mail e senha no Supabase Auth, checagem de autorização via RPC `eh_admin`, restauração de sessão e logout.
- Cadastro mediante link e foto/print, com leitura de texto por Tesseract.js, sugestão de categoria, revisão manual e recorte da imagem via Canvas.
- Upload de JPEG/PNG/WebP (até 5 MB) ao bucket `produtos-imagens` e criação de produto publicado no Supabase.
- Imagem ou ícone ilustrativo quando não há foto disponível; preços estáticos verificados podem aparecer, mas os itens importados do Supabase direcionam o usuário a consultar o preço na loja.

O GitHub Pages foi confirmado no histórico de implantação. A revisão atual verificou a implementação no código, mas não testou login, permissões do banco, upload ou publicação real no serviço externo.

## Como cadastrar produtos

1. Abra `cadastro.html` e autentique-se com uma conta autorizada.
2. Cole o link do produto e selecione foto/print; confira a identificação e categoria sugeridas.
3. Recorte a imagem, se necessário, e confirme os dados.
4. Publique e confira o produto na vitrine.

Use imagens e links autorizados e confirme título, categoria, disponibilidade e validade do link. A leitura automática do print pode falhar ou identificar o produto incorretamente.

Como alternativa, o catálogo estático pode ser editado em `data/products.json`. Cada produto possui `id`, `title`, `category`, `store`, `url`, `icon`, `image`, `price` e `verified`. Use dados reais; preço não verificado deve permanecer nulo ou marcado como não verificado.

## Arquitetura

| Arquivo ou serviço | Responsabilidade |
| --- | --- |
| `index.html` | Interface pública, filtros e leitura dos catálogos |
| `cadastro.html` | Formulário, autenticação, OCR, recorte e envio |
| `data/products.json` | Catálogo estático de referência |
| Supabase Auth / REST / Storage | Sessão, registros publicados e armazenamento de imagens |
| GitHub Pages | Hospedagem do frontend estático |

HTML, CSS e JavaScript sem framework, Supabase, Tesseract.js via CDN e Canvas. Para visualizar localmente, sirva os arquivos em HTTP (por exemplo, `python -m http.server 8000`). As funções remotas exigem conexão e configuração do Supabase.

## Limitações e pontos de atenção

- A busca abrange somente os itens do catálogo, não todos os anúncios dos marketplaces.
- Não há API oficial do Mercado Livre ou Shopee conectada para descoberta automática de produtos, atualização de preços, geração de links de comissão ou publicação em redes sociais.
- A vitrine carrega JSON e Supabase em requisições independentes; é necessário validar a ordem de carregamento, unificação e deduplicação dos catálogos.
- A proteção real dos dados depende de políticas RLS, Storage e autorização no Supabase; a checagem de acesso na página não substitui essas políticas. Não foi auditada a configuração remota.
- O site não processa pagamentos; compras ocorrem na loja parceira. Não incluir chaves privadas, service-role, senhas nem tokens de sessão no código ou nos commits.
- O catálogo de Cria RJ ainda é separado; não existe compartilhamento automático confirmado.

## Próximos passos

Validar permissões de cadastro e upload, corrigir e testar a junção dos catálogos, revisar imagens e links, avaliar APIs oficiais de afiliados e integração entre os projetos.

## Manutenção da documentação

Atualize o `README.md` e o [CHANGELOG.md](CHANGELOG.md) no mesmo commit ou pull request de cada mudança relevante. Diferencie o que está implementado, o que foi testado e o que permanece planejado. Não anuncie funcionalidades pendentes, não exponha credenciais e não crie uma versão de aplicativo apenas por revisar documentação.
