# SECURITY — chaves expostas no histórico do git (17 dez 2026)

**O repositório `vuyocossa41/deep-flow-synth` é público.** Por isso, tudo o que foi commitado esteve visível para qualquer pessoa desde o commit em que entrou.

## O que estava no histórico (só os nomes, nunca os valores)

| Ficheiro | Desde | Variável | Estado |
|---|---|---|---|
| `backend/.env` | `bac128f`, 26 mai 2026 | `GROQ_API_KEY` | preenchida, no formato de uma chave Groq real (`gsk_…`) |
| `backend/.env` | `bac128f`, 26 mai 2026 | `FIRECRAWL_API_KEY` | preenchida, no formato de uma chave Firecrawl real (`fc-…`) |
| `.env` | `bac128f`, 26 mai 2026 (2 versões) | `VITE_API_URL` | não é secreta; mostra o anfitrião do backend no Railway |

- Procurei padrões de chaves (Groq, Firecrawl, Tavily, OpenAI, Google) em todos os commits e em todas as branches. Só apareceram em `backend/.env`. Os `.pyc` em `backend/__pycache__/` contêm os *nomes* das variáveis, mas nenhum valor.
- `TAVILY_API_KEY` é lida pelo código, mas nunca foi commitada.
- `BENCHMARK_CASE_SECRET` só aparece nos documentos, como instrução para a guardar como secret do Worker.

## O que tens de fazer (só tu podes)

1. **Revogar a chave Groq** em console.groq.com › API Keys. Apagar a chave antiga e criar uma nova.
2. **Revogar a chave Firecrawl** em firecrawl.dev › Dashboard › API Keys. Apagar a chave antiga e criar uma nova. (No AXON, a Firecrawl foi substituída pela crawl4ai; se este projeto já não a usa, basta revogar.)
3. **Tavily:** não foi exposta por este repositório. Só a revogas se a chave tiver sido colada noutro sítio.
4. Pôr as chaves novas **só** nas variáveis do Railway (backend) e nos secrets do Cloudflare (`wrangler secret put`). Nunca num ficheiro do repositório. Sem este passo, o backend no Railway deixa de funcionar quando revogares as antigas.

## O que foi feito neste commit

- `.env` e `backend/.env` deixaram de ser rastreados (`git rm --cached`). Os ficheiros locais ficam como estão.
- `.gitignore` passa a ignorar `.env`, `.env.*` (exceto `.env.example`) e `backend/.env`.

## O que NÃO foi feito (precisa da tua aprovação)

- **Não reescrevi o histórico.** Os valores continuam nos commits antigos e no GitHub.
- Reescrever (com `git filter-repo` e um force-push em todas as branches) apagaria os valores *deste* repositório. Mas não chega a clones, forks e caches que já os tenham. **Só a revogação resolve.** A reescrita é limpeza depois disso.
- Fora deste âmbito, deixado como estava: `backend/__pycache__/*.pyc` está commitado. Não tem segredos, mas devia estar no `.gitignore`.
