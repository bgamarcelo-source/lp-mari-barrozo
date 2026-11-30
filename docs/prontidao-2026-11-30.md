# Prontidão de produção, bloco de segurança (30/11/2026)

Revisão pedida pelo Marcelo em 30/11/2026 (cartão #1111 do WORK), sobre `origin/main`. A página ainda não está
em domínio próprio: o que está no ar é a prévia do GitHub Pages (`bgamarcelo-source.github.io/lp-mari-barrozo/`,
com `noindex`), publicada em 10/11/2026 a partir do último commit.

| Item | Estado | Evidência | Conserto |
|---|---|---|---|
| Dependências | verde | `bun install --frozen-lockfile` e `bun audit`: nenhuma falha conhecida | nenhum |
| Segredo no código e no histórico | verde | Busca por `sk_`, `EAA`, `service_role`, `eyJ`, `APP_USR` em todos os commits: nada. Nenhum `.env` versionado (`.gitignore` cobre) | nenhum |
| Formulário e dado de visitante | verde | A página não tem formulário nem coleta: os botões levam ao WhatsApp, ao Instagram e ao checkout (ainda pendente em `config.checkoutUrl`) | quando o checkout entrar, conferir que o link é do provedor de pagamento oficial |
| HTML gerado | verde | Sem `dangerouslySetInnerHTML` nem `innerHTML`; o único iframe é o player do Google Drive com URL fixa no `src/config.ts` | nenhum |
| Prévia no ar sem sinal de invasão | verde | `curl` da prévia: sem `marquee`, sem link escondido, sem termo de aposta; domínios externos só Google Fonts | nenhum |
| Cabeçalhos | amarelo | O GitHub Pages manda HSTS, mas não deixa configurar `frame-ancestors` nem outros cabeçalhos | aplicar no host definitivo (Lovable ou Cloudflare) quando a página for para o domínio próprio |
| GTM e Pixel | pendente de produto | Ainda comentados no `index.html` | sem efeito de segurança hoje |
| Build | verde | `tsc --noEmit && vite build` verde | nenhum |

## Verificação

Local (o GitHub Actions está sem cobrança): `bun install --frozen-lockfile`, `bun audit` e `bun run build`.

Nada no código mudou nesta revisão; este PR só traz o relatório.
