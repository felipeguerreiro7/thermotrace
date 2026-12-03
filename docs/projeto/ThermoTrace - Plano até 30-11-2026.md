---
tipo: plano
projeto: ThermoTrace
contexto: pessoal-independente
atualizado: 2026-11-04
---

# Plano até 30/11/2026 — piloto pronto

Pedido do usuário em 04/11/2026: concluir o projeto até o fim do mês. "Concluir" segue o critério de piloto pronto da [[ThermoTrace - Central do projeto]]: dois clientes isolados, operadores identificados, leitura real validada contra o fornecedor, sincronização sem perda/duplicação, fechamento explícito, gráfico e relatório reproduzíveis, restauração de backup comprovada e acesso ThermoTrace auditado.

## Situação em 04/11

| Critério | Situação | Responsável |
|---|---|---|
| Clientes isolados, operadores, acesso auditado | Código pronto (WEB-10, WEB-11) | — |
| Gráfico e relatório reproduzíveis | Por coleta pronto; falta a viagem consolidada (WEB-12) | Desenvolvimento |
| Sincronização sem perda | Envio manual pronto; falta fila automática no Android | Desenvolvimento (ambiente Android a instalar) |
| Fechamento explícito | Código pronto; falta ensaio físico | Usuário + desenvolvimento |
| Leitura real validada (TT-005, A57) | Aberto; maior risco | Usuário, com etiqueta e celular |
| Publicação Render/domínio/HTTPS | Sem conferência; URL pública não registrada | Usuário (painel) + desenvolvimento |
| Backup e restauração | Não feito; pode exigir plano pago | Usuário decide custo; desenvolvimento faz roteiro |

## Semanas

1. **Até 09/11:** MFA da equipe ThermoTrace; ambiente Android neste computador e suíte JVM rodando. Usuário: URL do Render e status dos deploys.
2. **Até 16/11:** fila automática de envio no Android; visão da viagem consolidada no portal (WEB-12). Usuário: ensaio físico com roteiro fornecido (TT-005, checkpoint/final/STOP).
3. **Até 23/11:** correções do ensaio; ensaio ponta a ponta no ambiente publicado (WEB-04); backup e restauração.
4. **Até 30/11:** APK de piloto, revisão final, notas e lista do que fica para depois.

Risco principal: o ensaio físico. Se ele atrasar, o prazo atrasa junto; o restante não depende dele.

## Andamento

- 04/11: MFA da equipe ThermoTrace concluída e publicada no GitHub (semana 1, item 1).
- 04/11: ambiente Android montado e suíte JVM rodando (150 testes). Fila automática de envio adiantada da semana 2: Android 0.8.8, ver [[ThermoTrace - Envio automático Android 0.8.8]]. Roteiro do ensaio físico pronto: [[ThermoTrace - Roteiro do ensaio físico de novembro]].
- Pendente do usuário: URL do Render; ensaio físico; A57 no cabo para os testes instrumentados.
- 04/11: viagem consolidada no portal (WEB-12) adiantada da semana 2: [[ThermoTrace - Viagem consolidada WEB-12]]. Do software previsto para as semanas 1 e 2, falta só executar os testes instrumentados no aparelho.
- 04/11: backup e restauração comprovados localmente (semana 3 adiantada): [[ThermoTrace - Backup e restauração]]. Falta repetir com o banco do Render, o que depende do painel e da decisão de plano.
- 04/11: APK de piloto assinado gerado (semana 4 adiantada): [[ThermoTrace - APK de piloto assinado]]. Pendente do usuário: guardar cópia da chave de assinatura.
- 04/11 (tarde): cópia da chave feita no OneDrive, sem a senha; falta guardar a senha num gerenciador.
- 04/11: testes automáticos no GitHub Actions a cada push (API, portal e Android): `.github/workflows/testes.yml`. Comprovam o "clone limpo compila" do TT-010 e são a base do TT-062. Primeira execução verde na 3ª tentativa (ajustes: pacote `platforms;android-37.0` e padrão de arquivos do `node --test`).
- 04/11: acompanhamento da operação no portal (API 0.10): etiquetas sem leitura final com fim previsto da memória e atraso de envio dos celulares. [[ThermoTrace - Acompanhamento da operação]].
- 04/11: **URL do Render encontrada:** `https://thermotrace-api.onrender.com` responde `/api/v1/saude` com versão 0.10.0 e ambiente homologação; o deploy automático pelo GitHub está funcionando. Portal em `/portal`, rotas protegidas (401 sem login). Faltava HSTS (corrigido no código). O domínio `thermotrace.com.br` ainda não tem DNS apontado: pendente do usuário no registro do domínio + Custom Domain no Render. Isso destrava o WEB-04 (ensaio ponta a ponta no ambiente publicado) sem esperar o domínio.
- 04/11: manifesto de integridade para guardar fora do servidor (TT-060, API 0.11): [[ThermoTrace - Manifesto de integridade TT-060]]. Backlog com quadro consolidado do estado de cada cartão: [[ThermoTrace - Plano de ação e backlog]].
- **Atenção, 04/11:** o repositório no GitHub está **público** (abre sem login, inclusive o `nfcinstruct`, código do SDK do fabricante sem licença conhecida). A decisão registrada em [[ThermoTrace - Decisões e pendências]] era mantê-lo privado. Mudar a visibilidade é ação do usuário: GitHub → Settings → General → Danger Zone → Change visibility.
- 10/11: Render conferido pelo usuário. Operação entre empresas entregue (API 0.12, Android 0.8.9): [[ThermoTrace - Operação entre empresas]]. Achado no caminho: o app só oferecia volumes já monitorados, o que travaria o primeiro envio de uma carga nova; corrigido, pendente de conferência no WEB-04.
- 10/11, pendente do usuário: repositório continua público; domínio `thermotrace.com.br` sem DNS; ensaio físico; senha da chave de assinatura; backup no Render.
- 11/11: API 0.13: empresas de demonstração (`python -m app.demo_cli`), acompanhamento da transportadora, andamento da carga e correção da viagem simulada que aparecia como declaração do aplicativo. Portal conferido no navegador com dados fictícios. [[ThermoTrace - Operação entre empresas]].
- 21/11: PR #4 mesclado (viagem do servidor no app, Android 0.9.0). Site público, política de privacidade e termos (API 0.17, Android 0.9.1): [[ThermoTrace - Site público e privacidade 0.17]]. Pendente do usuário: dados do controlador, canal de privacidade e revisão jurídica.
- 22/11: WEB-04 iniciado. Conferências sem login no Render passaram (versão 0.17.0, 29 rotas protegidas, cabeçalhos, limite de login). Demonstração desligada no Render. Etapas com login, empresas fictícias e Android ficam com o usuário: [[ThermoTrace - Ensaio WEB-04 no Render]].
- 22/11: registro de acesso (API 0.17.1): o banco não guardava o IP prometido na política; agora sessão e auditoria gravam. [[ThermoTrace - Registro de acesso 0.17.1]].
- 22/11: suporte autorizado TT-051 (API 0.18): o cliente libera uma carga para a equipe ThermoTrace, com motivo e prazo de até 72 h, só para consulta e com cada consulta na auditoria dele. [[ThermoTrace - Suporte autorizado TT-051]].
- 22/11: relatório em PDF e gráfico em PNG no servidor (TT-041, API 0.19), mesmo arquivo a cada download e hash na auditoria. Falta só o laudo assinado. [[ThermoTrace - Relatório em PDF TT-041]].
- 22/11: melhorias de uso (portal 0.19.1, Android 0.9.2): auditoria legível, menu do celular, origem certa na viagem; tela inicial do app rolando inteira e envio logo após o vínculo. [[ThermoTrace - Melhorias portal 0.19.1 e Android 0.9.2]].
- 23/11: monitoramento do serviço (TT-066): a cada 30 min confere saúde, banco, versão publicada contra a main e páginas; falha abre issue no GitHub e fecha sozinha ao voltar. [[ThermoTrace - Monitoramento do serviço TT-066]].
- 03/12: painel do Render conferido com o usuário. Banco no plano pago `0.5c-1g` (US$ 19/mês) com Point-in-Time Recovery de 3 dias: o backup automático já existe. Falta comprovar uma restauração no Render e guardar cópia fora dele. Manutenção do Render em 08/12 às 02:10. [[ThermoTrace - Backup e restauração]].
