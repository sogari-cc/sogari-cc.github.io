---
title: Política de Privacidade Geral do Gastô
lang: pt-BR
---

# Política de Privacidade Geral

- **Vigência:** a partir do lançamento do Gastô
- **Controlador de dados pessoais:** DIEGO SOGARI
- **Contato de privacidade:** privacy@sogari.cc

## Importação de notas fiscais

O Gastô importa notas fiscais eletrônicas de consumidor (NFC-e) pelo link de consulta ou pela chave de acesso. O aplicativo lê o QR Code ou reconhece a chave impressa no dispositivo, usando a câmera ou uma imagem selecionada. O Gastô não grava nem envia as imagens usadas na leitura.

O Gastô consulta a nota por HTTPS e restringe a consulta e os redirecionamentos a endereços sob o domínio `gov.br`. O servidor consultado recebe os parâmetros do link e pode receber dados da conexão, como o endereço IP.

No dispositivo, o Gastô extrai os dados do estabelecimento, dos itens, dos totais, dos pagamentos e os metadados fiscais. Para comparar preços, pode inferir quantidades das embalagens e converter medidas. Quando identifica o município do emitente, guarda o código IBGE, o fuso horário e a data e hora de emissão. A página consultada e os dados extraídos não são enviados a servidores do desenvolvedor.

O Gastô não solicita nem extrai separadamente identificadores do comprador. O link pode conter CPF ou outro identificador do destinatário, especialmente em notas emitidas em contingência. O Gastô usa esses parâmetros na consulta e os preserva no código QR compartilhado. Quem receber o código poderá consultar a nota. [Nota Técnica 2025.001 da NFC-e (PDF)][nota-tecnica-nfce]

## Armazenamento

O Gastô guarda o histórico de notas, as preferências e o estado das dicas de uso na área privada do aplicativo no dispositivo, sem enviá-los a servidores do desenvolvedor. As notas na lixeira ficam no dispositivo até a restauração ou exclusão definitiva. Os dados locais do Gastô podem ser incluídos nos backups do sistema conforme os ajustes do dispositivo.

Para apagar os dados guardados na área privada do Gastô no iPhone, mantenha o ícone do Gastô pressionado na Tela de Início, toque em **Remover App**, depois em **Apagar App** e confirme. Os dados já sincronizados com o iCloud e os backups são gerenciados separadamente. [Como apagar apps no Suporte da Apple][apagar-apps]

## Importação e exportação de arquivos JSON

O Gastô lê e verifica os arquivos JSON no dispositivo, sem consultar o portal fiscal ou acessar a localização. O aplicativo assina os arquivos exportados com uma chave guardada no sistema de chaves do dispositivo. Se você ativar o Chaves do iCloud, a chave pode ser sincronizada entre dispositivos da mesma Conta Apple, sem enviar os dados da nota. Se a verificação falhar, você pode consultar a nota no portal pela chave de acesso. Nesse caso, o Gastô descarta as anotações do arquivo. O emissor determina a autenticidade da nota fiscal.

O JSON preserva o link de consulta, que pode incluir CPF ou outro identificador do destinatário. Quem receber o arquivo poderá consultar a nota pelo link. Quando disponíveis, o arquivo também inclui o código IBGE do município, a data e hora de emissão e as quantidades usadas para comparar preços.

Você pode salvar ou apagar as cópias no dispositivo ou no iCloud Drive. Se escolher outro destino ou compartilhar os arquivos, as cópias ficam sujeitas às regras do serviço ou do destinatário.

## Contato para suporte e sugestões

Você pode enviar sugestões e relatar problemas pelo menu de contato em Ajustes ou pelo endereço support@sogari.cc. Ao relatar um problema pelo aplicativo, o texto inicial da mensagem inclui o modelo geral do dispositivo, o nome e a versão do sistema e a versão e o número da compilação do Gastô. Você pode revisar e alterar a mensagem antes de enviá-la. O aplicativo não envia o e-mail automaticamente.

Ao receber sua mensagem, teremos acesso ao endereço de e-mail do remetente, ao nome que o serviço de e-mail informar e ao conteúdo e aos anexos que você enviar. Usaremos esses dados para responder, investigar problemas e avaliar sugestões de melhoria do Gastô.

## Seus direitos e como entrar em contato

Use o contato de privacidade informado no início desta política para tirar dúvidas ou exercer seus direitos em relação aos dados pessoais tratados pelo controlador. Conforme a LGPD, você pode pedir confirmação de tratamento, acesso, correção, informação sobre compartilhamento e, quando aplicável, bloqueio, anonimização, portabilidade ou exclusão.

Você também pode revogar seu consentimento e apresentar uma petição à Autoridade Nacional de Proteção de Dados (ANPD). [Direitos dos titulares na ANPD][direitos-titulares-anpd]

Caso entre em contato, usaremos os dados que você fornecer para responder e atender ao pedido. Manteremos as mensagens de suporte, sugestões e pedidos de privacidade durante o atendimento e por até 30 dias após o encerramento. Se uma obrigação legal ou uma controvérsia em andamento exigir retenção por mais tempo, conservaremos apenas as informações necessárias pelo prazo aplicável.

Para documentar o atendimento de pedidos formais, poderemos manter um registro separado com o número do caso, as datas de recebimento e encerramento, o tipo de pedido e a providência tomada. Se for necessário incluir algum dado pessoal nesse registro, ele será mantido apenas enquanto for necessário para comprovar o atendimento ou cumprir uma obrigação legal.

## Estatísticas de uso do aplicativo

A opção **Estatísticas de uso** vem desativada e pode ser alterada a qualquer momento em **Ajustes → Privacidade**. Ao desativá-la, o Gastô interrompe as medições e descarta os resumos ainda em memória.

Quando ativada, a opção registra resumos de desempenho agrupados da seguinte forma:

- **Importação pelo portal fiscal.** Duração das requisições, inclusive das que falham, duração da análise do HTML e tamanho das respostas de importações concluídas, por UF do emitente, identificada no dispositivo pela chave de acesso.
- **Busca em notas, produtos e orçamento.** Duração do processamento, por faixa de quantidade de dados e de tamanho do texto pesquisável em bytes.
- **Sincronização de notas pelo iCloud.** Duração das tentativas, por faixa de quantidade de notas transferidas e por sucesso ou falha.

Quando o aplicativo passa para segundo plano, o Gastô tenta enviar por HTTPS os resumos em memória e as versões do aplicativo e do iOS a um serviço hospedado na Cloudflare. O Workers Analytics Engine registra o horário de recebimento e guarda os resumos por três meses. O desenvolvedor usa os dados para acompanhar o desempenho do Gastô.

Após o primeiro envio bem-sucedido da sessão, **Relatórios enviados** em Ajustes mostra a data, a hora e o JSON dos envios, mesmo se você desativar as estatísticas. A lista fica em memória até o aplicativo ser encerrado.

Os relatórios não incluem links, chaves de acesso, termos de busca, itens ou valores das notas, localização ou identificadores da conta ou do dispositivo. A Cloudflare recebe o endereço IP da conexão para limitar requisições, sem gravá-lo no conjunto de estatísticas.

## Sincronização pelo iCloud

Quando os ajustes do iOS permitem que o Gastô use o iCloud, o aplicativo sincroniza automaticamente o conteúdo das notas fiscais, as alterações na lixeira e as exclusões definitivas. Os registros ficam no banco de dados privado do Gastô no Apple CloudKit, vinculado à sua Conta Apple. Após uma exclusão definitiva, o registro de sincronização conserva a chave de acesso e as datas de alteração para impedir que cópias antigas reapareçam.

Para controlar a sincronização no iPhone, abra **Ajustes**, toque no seu nome e em **iCloud**, depois em **Ver Tudo** ao lado de **Salvo no iCloud** e selecione **Gastô**. Ao desativar o acesso, as notas continuam disponíveis no dispositivo. Ao reativá-lo com a mesma Conta Apple, o Gastô concilia as alterações locais com as do iCloud. [Ajustes do iCloud por app no Suporte da Apple][icloud-apps]

Para gerenciar os dados já armazenados, abra **Ajustes → seu nome → iCloud → Armazenamento**. Se o Gastô estiver listado e o iOS oferecer uma opção para apagar seus dados, siga as instruções na tela. A sincronização pode voltar a enviar notas que ainda estejam no dispositivo. Se você não encontrar a opção ou quiser solicitar a exclusão dos dados armazenados no iCloud, use o contato de privacidade desta política. [Gerenciamento do armazenamento do iCloud no Suporte da Apple][icloud-storage]

## Atualizações desta política

Atualizaremos esta política quando houver mudança na forma como o Gastô trata seus dados. Se uma nova finalidade depender de consentimento, pediremos sua autorização antes de iniciar o tratamento.

[nota-tecnica-nfce]: https://www.nfe.fazenda.gov.br/Portal/exibirArquivo.aspx?conteudo=NvuzQGYd6E8%3D
[direitos-titulares-anpd]: https://www.gov.br/anpd/pt-br/assuntos/titular-de-dados-1/direito-dos-titulares
[icloud-apps]: https://support.apple.com/pt-br/118225
[icloud-storage]: https://support.apple.com/pt-br/108922
[apagar-apps]: https://support.apple.com/pt-br/101550
