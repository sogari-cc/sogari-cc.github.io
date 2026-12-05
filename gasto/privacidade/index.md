---
title: Política de Privacidade Geral do Gastô
lang: pt-BR
---

# Política de Privacidade Geral

- **Vigência:** a partir do lançamento do Gastô
- **Controlador de dados pessoais:** DIEGO SOGARI
- **Contato de privacidade:** privacy@sogari.cc

## Importação de notas fiscais

O Gastô permite importar uma nota fiscal eletrônica de consumidor (NFC-e) pelo link de consulta. A consulta começa assim que a câmera lê o código QR ou quando você toca em **Importar via link** após informar o endereço manualmente.

O Gastô usa a câmera apenas para ler o código QR. Durante a leitura, o aplicativo não grava nem envia imagens da câmera.

Para buscar a nota, o Gastô faz uma consulta por HTTPS ao endereço indicado no link. O aplicativo limita a consulta e eventuais redirecionamentos a endereços sob o domínio `gov.br`. O servidor que recebe a consulta tem acesso aos parâmetros do link e pode receber dados da conexão, como o endereço IP.

O Gastô processa a resposta no dispositivo, extraindo os dados do estabelecimento, itens comprados e seus detalhes, totais, formas e valores de pagamento e metadados fiscais da nota. Para comparar preços, o Gastô pode inferir no dispositivo as quantidades contidas nas embalagens a partir das descrições dos itens e converter as medidas informadas na nota.

O Gastô identifica o município do emitente pelo endereço informado na nota. Quando consegue resolver o município, o aplicativo guarda o código IBGE do município, seu fuso horário e a data e hora de emissão. A consulta à tabela de municípios e fusos horários ocorre no dispositivo.

O Gastô não pede nome, e-mail, CPF ou outros identificadores do comprador nem os extrai da página consultada como campos separados. Entretanto, o link de consulta poderá conter CPF ou outro identificador do destinatário, especialmente em notas emitidas em contingência. [Nota Técnica 2025.001 da NFC-e (PDF)][nota-tecnica-nfce]

O Gastô usa esses parâmetros na consulta e os preserva no link do código QR gerado para compartilhamento. Quem receber esse código poderá usá-lo para consultar a nota.

Na versão atual, o Gastô não envia os dados extraídos da nota nem a página consultada a servidores do desenvolvedor.

## Armazenamento

O Gastô guarda o histórico de notas na área privada do aplicativo no dispositivo. As notas movidas para a lixeira permanecem no dispositivo até serem restauradas ou excluídas definitivamente. Os arquivos do histórico são excluídos dos backups do sistema e não são enviados a servidores do desenvolvedor. As preferências de ajuste do aplicativo são guardadas no próprio dispositivo. O estado das dicas de uso também é salvo localmente, para lembrar quais dicas foram dispensadas e quais ações já foram realizadas, sem envio ao desenvolvedor.

## Importação e exportação de arquivos JSON

Ao selecionar **Importar JSON**, você pode escolher um ou mais arquivos. O Gastô lê no dispositivo os dados das notas e os metadados de importação salvos nesses arquivos. A leitura do arquivo ocorre sem consulta ao portal fiscal ou acesso à localização do dispositivo.

O JSON exportado inclui uma assinatura de autenticação do Gastô. O aplicativo guarda a chave no Chaves do dispositivo e a chave pode ser sincronizada entre dispositivos da mesma Conta Apple pelo Chaves do iCloud, quando ativado. A sincronização da chave não envia os dados da nota. A verificação do arquivo ocorre no dispositivo. Se o arquivo não puder ser verificado, a opção **Buscar no portal** consulta a nota usando a chave de acesso e descarta as anotações do arquivo. A autenticidade da nota fiscal é determinada pelo emissor.

O arquivo exportado preserva os parâmetros do link de consulta, que podem incluir CPF ou outro identificador do destinatário. Quem receber o arquivo poderá usar o link para consultar a nota. Quando disponíveis, o arquivo também inclui o código IBGE do município do emitente, a data e hora de emissão e as quantidades registradas para a comparação de preços.

Você pode exportar uma nota individualmente ou usar **Exportar seleção** na busca de notas fiscais para gerar um arquivo JSON separado para cada nota selecionada.

Ao exportar, poderá guardar os arquivos localmente ou escolher o seu iCloud Drive para manter cópias privadas. Caso escolha outro destino ou compartilhe os arquivos, as cópias estarão sujeitas às regras do serviço ou do destinatário escolhido. Você pode apagar os arquivos exportados via sistema de arquivos ou pelo serviço em que os salvou.

## Contato para suporte e sugestões

Você pode enviar sugestões e relatar problemas pelo menu de contato em Ajustes ou pelo endereço support@sogari.cc. Ao relatar um problema pelo aplicativo, o texto inicial da mensagem inclui o modelo geral do dispositivo, o nome e a versão do sistema e a versão e o número da compilação do Gastô. Você pode revisar e alterar a mensagem antes de enviá-la. O aplicativo não envia o e-mail automaticamente.

Ao receber sua mensagem, teremos acesso ao endereço de e-mail do remetente, ao nome que o serviço de e-mail informar e ao conteúdo e aos anexos que você enviar. Usaremos esses dados para responder, investigar problemas e avaliar sugestões de melhoria do Gastô.

Manteremos a correspondência de suporte e sugestões enquanto o atendimento estiver em andamento e por até 30 dias após seu encerramento. Se uma obrigação legal ou uma controvérsia em andamento exigir retenção por mais tempo, conservaremos apenas as informações necessárias pelo prazo aplicável.

## Seus direitos e como entrar em contato

Use o contato de privacidade informado no início desta política para tirar dúvidas ou exercer seus direitos em relação aos dados pessoais tratados pelo controlador. Conforme a LGPD, você pode pedir confirmação de tratamento, acesso, correção, informação sobre compartilhamento e, quando aplicável, bloqueio, anonimização, portabilidade ou exclusão.

Você também pode revogar seu consentimento e apresentar uma petição à Autoridade Nacional de Proteção de Dados (ANPD). [Direitos dos titulares na ANPD][direitos-titulares-anpd]

Caso entre em contato, usaremos os dados que você fornecer para responder e atender ao pedido. Manteremos a correspondência de privacidade enquanto o pedido estiver em andamento e por até 30 dias após seu encerramento. Se uma obrigação legal ou uma controvérsia em andamento exigir retenção por mais tempo, conservaremos apenas as informações necessárias pelo prazo aplicável.

Para documentar o atendimento de pedidos formais, poderemos manter um registro separado com o número do caso, as datas de recebimento e encerramento, o tipo de pedido e a providência tomada. Se for necessário incluir algum dado pessoal nesse registro, ele será mantido apenas enquanto for necessário para comprovar o atendimento ou cumprir uma obrigação legal.

## Estatísticas de uso do aplicativo

A opção **Estatísticas de uso** vem desativada. Você pode ativá-la ou desativá-la em **Ajustes → Privacidade** a qualquer momento. Ao desativá-la, o Gastô descarta os resumos que ainda estão em memória e interrompe as medições.

Quando a opção está ativada, o Gastô calcula a contagem de amostras, a soma, o mínimo e o máximo de cada métrica abaixo. Também conta quantas amostras caem em cada uma de 16 faixas predefinidas. A média é calculada a partir da soma e da contagem.

- Duração das requisições ao portal fiscal, incluindo as que falham.
- Duração da análise do HTML recebido do portal.
- Duração do processamento das buscas por notas fiscais.
- Duração do processamento das buscas por produtos.
- Duração do processamento das buscas por categorias e resumos personalizados do orçamento.
- Tamanho em bytes do HTML recebido nas importações concluídas pelo portal.
- Duração das tentativas de sincronização de notas pelo iCloud, agrupadas por faixa de quantidade de notas transferidas e por sucesso ou falha.

As métricas de importação pelo portal são agrupadas pela UF do emitente, extraída da chave de acesso da nota no dispositivo. Esses grupos permitem acompanhar o desempenho das importações e sua distribuição por UF.

As métricas de busca em notas e produtos são registradas quando o resultado ainda não está em cache, sem contar a espera enquanto você digita, e são agrupadas por faixa de quantidade de notas ou produtos. A busca no orçamento é medida quando você muda o termo de uma busca não vazia e há categorias ou resumos personalizados para consultar. As faixas dessa métrica consideram o número de categorias e resumos personalizados, as atribuições de classes de produtos às categorias e os vínculos de categorias ativas com resumos. As três métricas de busca também agrupam as medições por faixa de tamanho, em bytes, do texto pesquisável normalizado.

Os resumos ficam em memória. Quando o aplicativo passa para segundo plano, o Gastô tenta enviar os resumos, a versão do aplicativo e a versão do iOS por HTTPS a um serviço hospedado na Cloudflare. O Workers Analytics Engine registra o horário de recebimento e armazena os resumos por três meses. O desenvolvedor usa esses dados para acompanhar o desempenho do Gastô.

A opção **Relatórios enviados** aparece em Ajustes após o primeiro envio bem-sucedido da sessão. Você pode consultar a data, a hora e o JSON de cada envio dessa sessão, mesmo depois de desativar **Estatísticas de uso**. Essa lista fica apenas em memória e é descartada quando o aplicativo é encerrado.

O Gastô não inclui no envio links, chaves de acesso, termos de busca, itens ou valores das notas, localização do dispositivo ou identificadores da conta ou do dispositivo. A Cloudflare recebe o endereço IP da conexão. O serviço usa esse endereço para limitar o volume de requisições e não o grava no conjunto de dados de estatísticas.

## Sincronização opcional pelo iCloud

Ao ativar **Sincronizar notas pelo iCloud**, você permite que o Gastô sincronize suas notas fiscais, incluindo seu conteúdo, o estado na lixeira e as exclusões definitivas. Os registros ficam no banco de dados privado do Gastô no Apple CloudKit, vinculado à sua Conta Apple. Após uma exclusão definitiva, o registro de sincronização conserva a chave de acesso e as datas de alteração para impedir que cópias antigas reapareçam.

A opção vem desativada. Você pode desativá-la a qualquer momento nos ajustes em cada dispositivo que utilizar. As notas continuam disponíveis no dispositivo e os registros já enviados ficam no banco de dados privado associado à sua Conta Apple. Ao reativar a opção na mesma conta, o Gastô concilia as alterações locais com as que chegaram ao iCloud.

## Atualizações desta política

Atualizaremos esta política quando houver mudança na forma como o Gastô trata seus dados. Se uma nova finalidade depender de consentimento, pediremos sua autorização antes de iniciar o tratamento.

[nota-tecnica-nfce]: https://www.nfe.fazenda.gov.br/Portal/exibirArquivo.aspx?conteudo=NvuzQGYd6E8%3D
[direitos-titulares-anpd]: https://www.gov.br/anpd/pt-br/assuntos/titular-de-dados-1/direito-dos-titulares
