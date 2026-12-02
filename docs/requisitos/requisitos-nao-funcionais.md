# Requisitos não funcionais

## Integridade e rastreabilidade

| Código | Requisito |
|---|---|
| RNF-001 | A ocorrência, seus detalhes e o evento a publicar, quando houver, devem ser gravados na mesma transação. Uma falha antes da confirmação da transação deve desfazer a operação inteira. |
| RNF-002 | Os registros de uma OS devem preservar sua autoria e seu conteúdo. Revisões de orçamento, correções e novos testes devem acrescentar ocorrências ao histórico, mantendo as anteriores disponíveis para consulta. |
| RNF-003 | A sequência de ocorrências deve ser única dentro de cada OS. Cada evento deve manter o vínculo com a ocorrência de origem, inclusive quando as mensagens forem recebidas em outra ordem. |
| RNF-008 | Uma evidência só deve ficar disponível para consulta após a gravação do arquivo e de seu vínculo com a ocorrência. Arquivos gravados sem esse vínculo devem ser identificáveis para reconciliação. |
| RNF-012 | A confirmação do pagamento deve ser gravada por inteiro, uma única vez por OS, e atribuída à recepção autenticada. Um registro incompleto, duplicado ou pertencente a outra OS não pode liberar a entrega. |

## Processamento de eventos

| Código | Requisito |
|---|---|
| RNF-004 | Um evento deve permanecer pendente até que o serviço de mensageria confirme sua publicação e seu encaminhamento à fila. Após falha ou reinício, o publicador deve retomar o envio com o mesmo identificador. |
| RNF-005 | Entregas repetidas do mesmo evento a um consumidor devem produzir um único efeito, inclusive quando duas instâncias o receberem simultaneamente. |
| RNF-006 | O consumidor só deve confirmar o recebimento da mensagem depois de persistir o resultado. Uma falha deve permitir novo processamento. Falhas persistentes devem ficar disponíveis para inspeção e reprocessamento. |
| RNF-009 | Os registros operacionais devem permitir localizar, a partir da OS e do identificador do evento, se a falha ocorreu na publicação, na entrega da mensagem ou no consumidor. |

## Acesso, manutenção e implantação

| Código | Requisito |
|---|---|
| RNF-007 | O controle de acesso deve abranger tanto os registros da OS quanto os arquivos de evidência. O acesso externo deve usar conexão criptografada. Mensagens e logs devem conter apenas os dados necessários ao processamento e ao diagnóstico, sem credenciais nem endereços privados de acesso aos arquivos. |
| RNF-010 | O formato de cada evento deve ter uma versão identificável. A compatibilidade entre publicador e consumidor deve poder ser verificada por testes de contrato, inclusive para versões não suportadas. |
| RNF-011 | A configuração dos serviços de banco de dados, mensageria e armazenamento deve permitir a implantação em nuvem sem alterar o código. As credenciais devem ser fornecidas pelo ambiente de execução. Requisito complementar. |
