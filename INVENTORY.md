# INVENTORY — o que há aqui que o OMNIS não tem (17 dez 2026)

O OMNIS existe num só sítio: `vuyocossa41/axon-titan-engineering`, ramo `engineering/axon-infra` (`revenue/`). **Este repositório não contacta ninguém e não é um segundo OMNIS.** Este inventário diz o que daqui poderia ser copiado para lá, e com que licença. Nada foi copiado.

**Licença deste repositório:** não há ficheiro LICENSE. O código é do fundador (projeto Lovable), por isso pode ser copiado para o outro repositório, que é do mesmo dono. Se o repositório continuar público, convém declarar uma licença ou torná-lo privado.

**O OMNIS hoje:** páginas HTML geradas no servidor (Worker), sem React nem Recharts. Tudo o que é React aqui só serve se o OMNIS ganhar uma consola React. Até lá, é referência visual.

## Reutilizável (licença verificada no `package-lock.json`)

| O quê | Caminho | Licença | Nota |
|---|---|---|---|
| Biblioteca de componentes UI (45, padrão shadcn/ui sobre Radix) | `src/components/ui/*.tsx` | código próprio; dependências Radix MIT, `class-variance-authority` Apache-2.0, `tailwind-merge`/`clsx` MIT | base para uma consola privada |
| Gráfico de área com Recharts | `src/components/demo/screens/NumbersScreen.tsx` (só o padrão `AreaChart`/`ResponsiveContainer`) | Recharts 3.8.1 MIT | aproveitar o gráfico, **não** os números da demo |
| Sparkline em SVG puro, sem dependências | `src/components/demo/Sparkline.tsx` (55 linhas) | código próprio | a única peça que funciona tal como está num HTML de servidor, depois de passar o SVG para string |
| Grafo de orquestração animado | `src/components/demo/OrchestrationGraph.tsx` | código próprio; framer-motion MIT | visual de pipeline para a consola |
| Feed de sinais, trilho de agentes, cabeçalho de fase | `src/components/demo/SignalFeed.tsx`, `AgentRail.tsx`, `PhaseHeader.tsx` | código próprio; framer-motion MIT, lucide-react ISC | referência para o ecrã SIG da consola |
| Sinais públicos gratuitos de domínio | `src/lib/scout-api/free-signals.ts` (idade do domínio por RDAP, PageSpeed, deteção da stack a partir do HTML) | código próprio | não são factos do registo: só contexto, nunca numa mensagem sem fonte. Por verificar: a quota do PageSpeed sem chave e se o `logo.clearbit.com` ainda responde |

## Não reutilizável (choca com as regras do OMNIS ou do AXON)

| O quê | Caminho | Porquê |
|---|---|---|
| Mensagens escritas por LLM | `backend/scout_agent.py`, `src/lib/scout-api/groq.ts` (`generateMessage`) | seria um segundo sistema a escrever a pessoas, sem o escritor determinístico, sem a guarda de envio e sem `approved_by`/`approved_at` |
| Pontuação de leads por palavras-chave | `src/lib/scout-api/logic.ts` (`scoreLead`, `detectCompanySize`) | é um "score" (linguagem proibida desde o Eval-1) e as heurísticas não têm fonte |
| Firecrawl e Tavily | `src/lib/scout-api/firecrawl.ts`, `tavily.ts` | serviços pagos; no AXON a Firecrawl foi substituída pela crawl4ai no GitHub Actions |
| Dados e ecrãs de demonstração | `src/lib/demo-data.ts`, `src/components/demo/screens/*` (exceto o padrão do gráfico) | números ilustrativos; a regra diz que nenhum número de ROI entra numa mensagem sem vir de dados ou de medição |
| Formulário de qualificação | `src/components/demo/QualificationGate.tsx` | recolhe dados de quem visita a página; `CUSTOMER_REAL_DATA=NOT_AUTHORIZED` |
| Backend no Railway | `backend/` | duplicaria o Worker do OMNIS |
