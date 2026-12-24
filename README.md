# Lab AppSec — SAST, DAST e SCA

Laboratório prático de segurança de aplicações executado em 24/12/2026 sobre o **OWASP Juice Shop** rodando localmente em Docker (somente localhost), aplicação intencionalmente vulnerável de treino.

Objetivo: executar as três frentes clássicas de AppSec — análise de composição (SCA), análise estática (SAST) e análise dinâmica (DAST) —, validar os achados manualmente e registrar o que cada técnica enxerga e o que ela não enxerga.

| Frente | Ferramenta | Alvo | Resultado |
| --- | --- | --- | --- |
| SCA | Trivy | Imagem Docker do Juice Shop | 63 vulnerabilidades em dependências (62 altas/críticas no pacote Node.js) |
| SAST | Semgrep (`p/security-audit`) | Código-fonte clonado | 6 achados validados manualmente |
| DAST | OWASP ZAP (baseline) | Aplicação em execução local | 8 tipos de alerta (2 médios, 3 baixos, 3 informativos) |

## SCA — Trivy

Na análise de composição sobre a imagem do Juice Shop, foram identificadas 63 vulnerabilidades em dependências, das quais 62 de severidade alta ou crítica no pacote Node.js (52 altas, 10 críticas), todas com versão corrigida disponível. O achado prioritário é o crypto-js 3.3.0 (CVE-2023-46233, crítica), cuja derivação de chave PBKDF2 é drasticamente mais fraca que o especificado; a correção é atualizar para 4.2.0. Predominam falhas de negação de serviço em bibliotecas de parsing, como @fastify/busboy (CVE-2026-19481, alta, correção 3.2.1) e basic-ftp (CVE-2026-102990, alta, correção 6.2.1). Recomendação: atualizar as dependências e adotar varredura SCA contínua no pipeline para impedir regressão.

## SAST — Semgrep

Na análise estática do código-fonte, foram validados manualmente 6 achados. Entre eles, injeção de JavaScript: dados controlados pelo usuário são inseridos em contexto de script sem codificação adequada, permitindo que um atacante injete código executado no navegador da vítima (XSS). Também foi detectada uma credencial definida diretamente no código-fonte (hardcoded secret): quem obtém acesso ao repositório passa a conhecer a senha, sem precisar atacar a aplicação. Recomenda-se codificar a saída conforme o contexto, remover o segredo do código, rotacionar a credencial exposta e fornecê-la por cofre de segredos (vault) ou, no mínimo, variável de ambiente fora do repositório.

## DAST — OWASP ZAP (baseline)

O scan dinâmico baseline retornou 8 tipos de alerta: 2 médios, 3 baixos e 3 informativos, sem alertas altos. Os médios são a ausência do cabeçalho Content Security Policy (CSP), camada de defesa contra XSS e injeção de dados, e uma má configuração de CORS (Cross-Domain Misconfiguration), que pode permitir leitura de dados por origens não autorizadas. Entre os baixos, destacam-se a ausência dos cabeçalhos Cross-Origin-Embedder-Policy e Cross-Origin-Opener-Policy e o uso de funções JavaScript perigosas (Dangerous JS Functions), que conversa diretamente com o achado de injeção do SAST. Recomendação: definir CSP restritiva, revisar a política de CORS para origens explicitamente necessárias e adicionar os cabeçalhos de isolamento cross-origin.

## Comparação entre as técnicas

Cada técnica enxergou uma camada diferente. O SCA expôs o risco herdado das dependências, invisível para quem só olha o código próprio. O SAST encontrou as falhas no código da aplicação, incluindo uma credencial que nenhum teste externo veria. O DAST mostrou como a aplicação se apresenta para fora: cabeçalhos ausentes e CORS permissivo são problemas de configuração e comportamento em tempo de execução. O DAST retornou menos alertas porque o scan baseline é predominantemente passivo, sem autenticação e sem exploração ativa; ele não substitui as outras técnicas, complementa. É por isso que um programa AppSec maduro combina SAST, DAST e SCA.

## Como reproduzir

Pré-requisitos: Docker Desktop e Git. Todos os comandos em PowerShell, a partir de uma pasta de trabalho (ex.: `C:\lab-appsec`).

Subir o alvo somente em localhost:

```powershell
docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

SCA com Trivy (o volume `trivy-cache` guarda o banco de vulnerabilidades entre execuções):

```powershell
docker run --rm -v trivy-cache:/root/.cache/trivy aquasec/trivy:latest image --timeout 15m bkimminich/juice-shop
docker run --rm -v trivy-cache:/root/.cache/trivy -v ${PWD}:/saida aquasec/trivy:latest image --timeout 15m --format json --output /saida/trivy-juice-shop.json bkimminich/juice-shop
```

SAST com Semgrep sobre o código clonado:

```powershell
git clone --depth 1 https://github.com/juice-shop/juice-shop.git
docker run --rm -v ${PWD}:/src semgrep/semgrep semgrep --config p/security-audit /src/juice-shop
```

DAST baseline com OWASP ZAP contra o alvo local:

```powershell
docker run --rm -v ${PWD}:/zap/wrk zaproxy/zap-stable zap-baseline.py -t http://host.docker.internal:3000 -r zap-relatorio.html
```

## Limites

Alvo de treino intencionalmente vulnerável, com dependências antigas de propósito; os números não representam uma aplicação de produção. DAST apenas baseline/passivo, sem autenticação e sem ataques ativos. SAST com regras públicas, sem regras customizadas. Achados do SAST validados manualmente; alertas do DAST interpretados a partir do relatório, sem exploração de prova de conceito.

## Evidências

Prints e saídas da execução na pasta [`evidencias`](evidencias):

- [Resumo Trivy — altas e críticas](evidencias/Report_Summary-altas-criticas.txt)
- Execução do Trivy baixando o banco de vulnerabilidades:

![Trivy em execução](evidencias/rodando-docker-trivy.png)

- Comando Trivy filtrado por severidade HIGH,CRITICAL:

![Comando Trivy HIGH,CRITICAL](evidencias/comando-docker-vulnerabiliades.png)

- Alertas do DAST (OWASP ZAP baseline):

![Relatório ZAP](evidencias/image.png)

## Autor

Alex Lopes — cibersegurança, SOC/defesa e segurança de aplicações. Portfólio: https://alexgleiton.com.br
