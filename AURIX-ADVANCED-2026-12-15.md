# AURIX IA Advanced — Atualização técnica | Technical update

**15 de dezembro de 2026 / December 15, 2026**

## Português

A AURIX IA Advanced foi implantada no ambiente privado experimental do projeto VORTEXA. A atualização reúne identidade institucional, raciocínio determinístico GENOMA, catálogo SKILLS, recuperação semântica COLIBRI e inferência local GPT-OSS 20B.

Resultados registrados nos testes internos:

| Verificação | Resultado |
| --- | --- |
| Regressão integrada | 48/48 |
| Testes reais avançados antes da implantação | 4/4 |
| Verificações de identidade, catálogo, GENOMA e limites após implantação | 4/4 |
| Recuperação semântica (uma consulta) | 5,30 s |
| Controle negativo semântico (uma consulta) | 3,09 s |
| GPT-OSS local (uma consulta) | 50,23 s |
| GPT-OSS com COLIBRI (uma consulta) | 41,46 s |
| Chamadas a APIs pagas nestes testes | 0 |

Os sete itens do catálogo SKILLS têm diferentes níveis de validação; isso não significa sete ferramentas liberadas para execução irrestrita. As novas rotas de memória institucional permanecem restritas por padrão. A implantação é experimental e não representa disponibilidade comercial geral, auditoria independente, garantia de desempenho, validação financeira ou autorização regulatória. Qualidade das respostas, isolamento entre clientes, licenciamento e capacidade sob carga ainda exigem avaliação.

### Piloto no site oficial

O modo Advanced foi disponibilizado na página inicial https://aurix.vortexaofficial.com/ como opção experimental. O conector autenticado na Contabo respondeu HTTP 200 em 22,36 s e o teste pelo formulário público confirmou o resultado 323 e a origem GPT-OSS 20B local. As duas novas rotas de memória privada foram bloqueadas. O modo Advanced usa apenas a pergunta atual, sem histórico ou pesquisa externa, com limite de 794 caracteres, limitação adicional por localidade e sem fallback silencioso para outro modelo. O chat gratuito original permanece disponível. O faturamento e as assinaturas continuam desabilitados; a capacidade simultânea e o isolamento comercial ainda não estão certificados.

## English

AURIX AI Advanced has been deployed in the VORTEXA project's private experimental environment. The update combines an institutional AI identity, GENOMA deterministic reasoning, the SKILLS catalog, COLIBRI semantic retrieval and local GPT-OSS 20B inference.

Internal results: 48/48 integrated regression tests, 4/4 advanced live tests before deployment and 4/4 post-deployment checks for identity, catalog, deterministic reasoning and scope limits. Single-query timings were 5.30 s for semantic retrieval, 3.09 s for a semantic negative control, 50.23 s for standalone GPT-OSS and 41.46 s for GPT-OSS with COLIBRI. No paid API calls were used in these tests. Infrastructure costs remain.

Institutional memory routes are restricted by default. These internal results are not an independent audit, general commercial availability, a performance guarantee, financial validation or regulatory authorization. Response quality, tenant isolation, licensing and load capacity remain under evaluation.

### Official website pilot

The original AURIX homepage now offers an opt-in experimental Advanced mode. The authenticated Contabo bridge returned HTTP 200 in 22.36 seconds; an end-to-end browser form test confirmed the correct response (323) and the local GPT-OSS 20B backend. Two new private-memory routes were blocked in local tests. Advanced processes only the current question, with a 794-character limit, additional per-location rate limiting, no external research and no silent model fallback. Existing free chat remains available. Billing and subscriptions are disabled; concurrent capacity and commercial tenant isolation are not certified.

Official Advanced release page: https://aurix.vortexaofficial.com/advanced

Official project: https://vortexaofficial.com/

Contact: contato@vortexaofficial.com
