# Requisitos funcionais

## Atendimento

| Código | Requisito |
|---|---|
| RF-001 | O sistema deve autenticar o usuário e autorizar as operações conforme o perfil de cliente, recepção ou técnico. O cliente só pode acessar as próprias ordens de serviço. |
| RF-002 | A recepção deve poder localizar ou cadastrar o cliente e o veículo, reutilizando os cadastros em atendimentos posteriores. |
| RF-003 | Ao abrir uma ordem de serviço (OS), a recepção deve registrar o cliente, o veículo e a data e hora da solicitação. A abertura deve identificar o atendente responsável. |
| RF-004 | O técnico deve registrar separadamente o relato do cliente e o diagnóstico do veículo, com a autoria e o horário de cada registro. |

## Orçamento e peças

| Código | Requisito |
|---|---|
| RF-005 | O técnico deve poder elaborar um orçamento com serviços, peças, quantidades e valores unitários. O cliente deve poder consultar os itens e o valor total da versão apresentada. |
| RF-006 | O cliente deve poder aprovar ou reprovar a versão vigente do orçamento. A decisão deve identificar o cliente, a versão e a data e hora da resposta. |
| RF-007 | Após uma reprovação, deve ser possível cancelar a OS ou emitir uma nova versão do orçamento para apreciação do cliente. As versões anteriores e suas respostas devem permanecer no histórico. |
| RF-008 | O técnico deve indicar se o reparo exige peças. Quando exigir, o sistema deve registrar as peças necessárias, as quantidades e a disponibilidade verificada para o serviço. |
| RF-009 | A OS deve registrar as peças reservadas. Em caso de falta, o técnico deve poder registrar a solicitação de reposição e a chegada das peças antes da reserva. |

## Manutenção e entrega

| Código | Requisito |
|---|---|
| RF-010 | Cada atividade ou mudança de etapa deve gerar uma ocorrência na OS, com sequência, descrição, responsável, horário do fato, horário do registro e situação resultante. |
| RF-011 | O técnico deve registrar o procedimento executado em cada intervenção e, quando houver consumo de peças, informar quais foram aplicadas e em que quantidade. |
| RF-012 | O técnico deve poder anexar fotos e vídeos a uma ocorrência. O registro da atividade deve ser aceito mesmo sem anexo. Cada arquivo enviado deve identificar a ocorrência e o autor do envio. |
| RF-013 | Cada teste final deve registrar o procedimento, o resultado e o técnico responsável. Se houver reprovação, a OS deve voltar ao reparo e exigir novo teste antes da conclusão. |
| RF-014 | O técnico deve poder concluir o serviço após a aprovação no teste final. A recepção deve registrar a entrega do veículo, com atendente e horário, após a confirmação do pagamento. A entrega encerra a OS. |
| RF-020 | Após a conclusão do serviço, a recepção cobra o cliente fora do sistema. Na OS, deve poder registrar a pendência ou confirmar o recebimento, informando o valor em reais e a forma de pagamento (Pix, dinheiro ou cartão). A confirmação deve identificar o atendente e a data e hora. A entrega permanece bloqueada até a confirmação na própria OS. |

## Histórico e comunicação

| Código | Requisito |
|---|---|
| RF-015 | A equipe deve poder consultar o histórico da OS em ordem de registro, com responsáveis, diagnósticos, versões de orçamento, intervenções, testes, peças, evidências e confirmação do pagamento. |
| RF-016 | O cliente deve poder acompanhar o andamento de sua OS e consultar os orçamentos, as evidências e os avisos relacionados ao atendimento. |
| RF-017 | O cliente deve receber um aviso no portal a cada versão de orçamento disponibilizada e na conclusão do serviço. Cada aviso deve remeter à ocorrência que o originou. |
| RF-018 | O sistema deve registrar os eventos de orçamento disponibilizado e serviço concluído, publicá-los para processamento assíncrono e permitir identificar o evento que originou cada aviso. |
| RF-019 | A equipe deve poder filtrar o histórico por tipo de ocorrência, mantendo a sequência original dos registros. Requisito complementar. |
