---
title: Política de Privacidade Geral do Gastô
lang: pt-BR
---

# Política de Privacidade Geral

- **Vigência:** a partir do lançamento do Gastô
- **Controlador de dados pessoais:** DIEGO SOGARI
- **Contato de privacidade:** <privacy@sogari.cc>

## Notas fiscais

### Importação de notas

O Gastô importa notas fiscais eletrônicas de consumidor (NFC-e) pelo link de consulta ou pela chave de acesso. O aplicativo usa a câmera ou uma imagem selecionada para ler o QR Code ou reconhecer a chave de acesso que aparece na nota. A leitura e o reconhecimento ocorrem no dispositivo. O Gastô não grava nem envia as imagens usadas na leitura.

O Gastô consulta a nota por HTTPS e restringe a consulta e os redirecionamentos a endereços sob o domínio `gov.br`. O servidor consultado recebe os parâmetros do link e pode receber dados da conexão, como o endereço IP.

Ao importar um arquivo CSV do Portal Pessoa Física da Receita Estadual do RS, o Gastô lê o arquivo no dispositivo e usa as chaves de acesso das NFC-e elegíveis para consultar o portal fiscal. O Gastô não envia o arquivo CSV.

No dispositivo, o Gastô extrai os dados do estabelecimento, dos itens, dos totais, dos pagamentos e os metadados fiscais. Para comparar preços, o Gastô pode inferir quantidades das embalagens e converter medidas.

O Gastô também guarda a data e hora de emissão e o código IBGE do município do emitente quando consegue determiná-los. A página consultada e os dados extraídos não são enviados a servidores do desenvolvedor.

O Gastô não solicita nem extrai separadamente identificadores do comprador. O link de consulta pode conter CPF ou outro identificador do destinatário, especialmente em notas emitidas em contingência. O Gastô usa esses parâmetros na consulta. [Nota Técnica 2025.001 da NFC-e (PDF)][nota-tecnica-nfce]

### Exportação e reimportação de notas

O Gastô exporta notas fiscais em arquivos JSON e os assina com uma chave secreta guardada no sistema de chaves do dispositivo. Se você ativar o Chaves do iCloud, a chave pode ser sincronizada entre dispositivos da mesma Conta Apple, sem enviar os dados da nota.

O JSON preserva o link de consulta, que pode incluir CPF ou outro identificador do destinatário. Quem receber o arquivo poderá consultar a nota pelo link. Quando disponíveis, o arquivo também inclui o código IBGE do município, a data e hora de emissão, as quantidades usadas para comparar preços e suas correções manuais.

O Gastô também pode gerar no dispositivo uma imagem com o QR Code do link de consulta da nota, incluindo os parâmetros que possam identificar o destinatário. Quem receber a imagem compartilhada poderá consultar a nota pelo código.

Você pode salvar e gerenciar as cópias exportadas no dispositivo ou no iCloud Drive. Se escolher outro destino ou compartilhar os arquivos, as cópias ficam sujeitas às regras do serviço ou do destinatário.

Ao reimportar arquivos JSON, o Gastô os lê e os verifica no dispositivo, sem consultar o portal fiscal ou acessar a localização.

Se ocorrer um erro durante uma importação em lote, você pode escolher **Buscar no portal** para as notas cujo link de consulta ou chave de acesso estiver disponível. Ao consultar o portal após uma falha na verificação de um arquivo JSON, o Gastô importa os dados fiscais sem incorporar as anotações desse arquivo. O emissor determina a autenticidade da nota fiscal.

### Atalhos e Siri

**Escanear nota fiscal** abre o scanner do Gastô. **Importar nota fiscal** recebe um link de consulta, uma chave de acesso ou uma imagem, usa o processo de importação descrito acima e devolve ao Atalhos uma referência à nota, identificada pela chave de acesso, com o nome do estabelecimento e a data de emissão quando disponíveis.

**Buscar notas fiscais** consulta as notas ativas salvas no dispositivo por texto, chave de acesso ou datas de emissão e devolve referências às notas. **Exportar nota fiscal** devolve um arquivo JSON assinado com os dados da nota selecionada. Buscar e exportar notas não consultam o portal fiscal.

**Buscar cartões do orçamento** e **Buscar classes de produtos** consultam os dados locais e devolvem referências às categorias, aos resumos do orçamento e às classes de produtos.

**Exportar relatório de gastos** usa as notas fiscais, as classes de produtos e os cartões do orçamento salvos no dispositivo para devolver um arquivo CSV com tendências de gastos e distribuições por estabelecimento e classe de produtos.

**Consultar resumo de preços da classe** usa as notas e as atribuições de classe locais para devolver estatísticas de preços por unidade e período, a quantidade de registros e, quando disponíveis, a data, o produto e o estabelecimento do último preço registrado. As ações de orçamento e classes de produtos não consultam o portal fiscal nem enviam os dados a servidores do desenvolvedor.

As ações que você adicionar aos atalhos podem usar os resultados, salvar os arquivos ou compartilhá-los com serviços ou destinatários que você escolher.

## Biblioteca e estatísticas

### Armazenamento no dispositivo

O Gastô guarda as notas fiscais, as quantidades inferidas para comparação de preços (e suas eventuais correções manuais), as classes de produtos e suas atribuições, as regras de classificação, os cartões do orçamento e seus vínculos, as preferências do aplicativo e o estado das dicas de uso na área privada do aplicativo no dispositivo, sem enviá-los a servidores do desenvolvedor.

As classes de produtos continuam salvas e disponíveis mesmo sem produtos ou categorias vinculados. Você pode excluí-las ou mesclá-las explicitamente.

As sugestões de classificação dispensadas, as unidades escolhidas para o histórico de preços, as preferências de exibição do orçamento e as classes de produtos fixadas são mantidas separadamente em cada dispositivo. As notas na lixeira ficam no dispositivo até a restauração ou exclusão definitiva.

Os dados locais do Gastô podem ser incluídos nos backups do sistema conforme os ajustes do dispositivo.

Para apagar os dados guardados na área privada do Gastô, apague o aplicativo do iPhone. Os dados já sincronizados com o iCloud e os backups são gerenciados separadamente. [Como apagar apps no Suporte da Apple][apagar-apps]

### Sincronização pelo iCloud

Quando os ajustes do iOS permitem que o Gastô use o iCloud, o aplicativo sincroniza automaticamente o conteúdo das notas fiscais, as alterações na lixeira e as exclusões definitivas. Também sincroniza as classes de produtos, com suas renomeações, mesclas e exclusões, as atribuições de classe por estabelecimento e código de produto e as regras de classificação, com suas condições e sua ordem. Os cartões do orçamento são sincronizados com seus limites, observações, vínculos e exclusões.

Os registros ficam no banco de dados privado do Gastô no Apple CloudKit, vinculado à sua Conta Apple.

Ao excluir definitivamente uma nota fiscal, ela deixa de aparecer no Gastô. O conteúdo é removido do dispositivo e do iCloud quando a exclusão é sincronizada. Se a nota nunca foi sincronizada, o conteúdo é removido do dispositivo na próxima vez que o aplicativo for iniciado. Os outros dispositivos removem suas cópias quando sincronizam. Há duas exceções:

- **Recuperação de arquivos danificados.** Se o Gastô precisar recuperar uma biblioteca danificada, ele guarda os arquivos danificados no dispositivo e deixa de fazer ali a limpeza de conteúdos sem uso, para não apagar notas que ainda não foram enviadas. O conteúdo de notas excluídas pode então permanecer nesse dispositivo até que o aplicativo seja apagado.
- **Envio interrompido.** Se a nota for excluída depois de um envio que não chegou a ser concluído, uma cópia do conteúdo pode permanecer temporariamente no seu banco de dados privado do iCloud até ser removida pela limpeza periódica realizada durante a sincronização, após pelo menos sete dias.

O histórico de sincronização conserva a chave de acesso das notas excluídas, as datas das alterações e, quando aplicável, a origem técnica de alterações automáticas (como o formato de importação, uma automação do Atalhos ou o identificador de uma regra de classificação). Ele também pode conservar dados anteriores de classes, regras e cartões do orçamento alterados ou excluídos. O Gastô usa esse histórico para conciliar os dispositivos, explicar a origem de conflitos e impedir que dados excluídos reapareçam.

Para controlar a sincronização no iPhone, abra **Ajustes → [seu nome] → iCloud → Ver Tudo**, ao lado de **Salvo no iCloud**, e selecione **Gastô** para ativar ou desativar a sincronização. Ao desativar o acesso, os dados continuam disponíveis localmente. Ao reativá-lo com a mesma Conta Apple, o Gastô concilia as alterações locais com as do iCloud. Se você usar outra Conta Apple, a sincronização fica pausada e os dados do dispositivo não são enviados a essa conta. [Ajustes do iCloud por app no Suporte da Apple][icloud-apps]

Para gerenciar os dados já sincronizados, abra **Ajustes → [seu nome] → iCloud → Armazenamento** e selecione **Gastô**. Se o iOS oferecer uma opção para apagar seus dados, siga as instruções na tela. Se os dados do Gastô no iCloud forem apagados ou substituídos, a sincronização fica pausada. Os dados que estão no dispositivo só voltam a ser enviados se você escolher essa opção no aviso do aplicativo. Se você não encontrar a opção ou quiser solicitar a exclusão dos dados armazenados no iCloud, use o contato de privacidade desta política. [Gerenciamento do armazenamento do iCloud no Suporte da Apple][icloud-storage]

### Relatórios de uso do aplicativo

A opção **Estatísticas de uso** vem desativada. O Gastô pede sua escolha antes de ativá-la e a guarda no dispositivo. Você pode alterá-la a qualquer momento em **Ajustes → Privacidade**. Ao desativá-la, o Gastô interrompe as medições e descarta os resumos ainda não enviados.

Quando ativada, a opção registra resumos de desempenho e contagens de operações agrupados da seguinte forma:

- **Importação pelo portal fiscal.** Duração das requisições, inclusive das que falham, duração do processamento das páginas e tamanho das respostas de importações concluídas, por UF do emitente, identificada no dispositivo.
- **Busca em notas, produtos e orçamento.** Duração do processamento, por faixa de quantidade de dados e de tamanho do texto pesquisável em bytes.
- **Sincronização pelo iCloud.** Duração das sincronizações que transferem dados, encontram conflitos, aguardam dados ou falham, agrupada por esse resultado. Registra também o tamanho em bytes de cada conteúdo de nota, conjunto de alterações e cópia da biblioteca transferido, por envio ou recebimento. Sincronizações sem novidades, canceladas ou sem uma conta do iCloud disponível não são registradas. Os relatórios não incluem o conteúdo nem os identificadores dos registros.
- **Planos e compras.** Duração e resultado do carregamento das opções de cobrança e da restauração de assinaturas. Também registra a quantidade de tentativas de compra, agrupada pelo plano, pela opção de cobrança mensal ou anual e pelo resultado: compra verificada, cancelamento, aprovação pendente ou falha.
- **Dicas de uso.** Contagens de encerramento das dicas exibidas na sessão, agrupadas pelo identificador fixo da dica e pelo motivo: fechamento, ação realizada ou limite de exibições ou de tempo atingido. Quando uma dica oferece avaliação, os relatórios também contam os votos positivos ou negativos, sem texto livre. Os controles de avaliação só aparecem com **Estatísticas de uso** ativada.

Quando o aplicativo passa para segundo plano, o Gastô tenta enviar por HTTPS os resumos que estão em memória a um serviço do desenvolvedor hospedado na Cloudflare. Os relatórios incluem a versão do iOS e, quando disponíveis, a versão do aplicativo, o número da compilação, o modelo de hardware do dispositivo e a origem da instalação (como App Store ou TestFlight). Esse serviço registra o horário de recebimento e guarda os resumos por três meses. O desenvolvedor usa os dados para acompanhar o uso e o desempenho e diagnosticar falhas nas operações do Gastô, considerando esses contextos.

Após o primeiro envio bem-sucedido da sessão, **Relatórios enviados** em Ajustes mostra a data, a hora e os dados dos envios em formato JSON. Esta tela fica disponível mesmo se você desativar as estatísticas. A lista fica em memória até o aplicativo ser encerrado.

Na tela de um relatório, você pode compartilhar seu conteúdo completo como um arquivo JSON. O compartilhamento só ocorre por sua iniciativa. Você escolhe o destino, e as cópias compartilhadas ficam sujeitas às regras do serviço ou do destinatário escolhido.

Os relatórios não incluem links, chaves de acesso, termos de busca, itens ou valores das notas, localização ou identificadores da conta, da instalação ou de um dispositivo individual. O modelo de hardware identifica uma categoria de dispositivos, não um aparelho específico. A Cloudflare recebe o endereço IP da conexão para limitar requisições, sem gravá-lo no conjunto de estatísticas.

## Planos e assinaturas

As compras, as cobranças e o gerenciamento das assinaturas do Gastô são processados pela Apple por meio da App Store. O Gastô não solicita nem recebe os dados do seu cartão ou de outro meio de pagamento.

O aplicativo usa o StoreKit para obter e verificar informações de compras e assinaturas fornecidas pela Apple, como identificadores de produtos e transações, datas de compra, vencimento e revogação, situação e opção de renovação e elegibilidade para avaliação gratuita. O Gastô usa essas informações no dispositivo para determinar o acesso aos recursos dos planos, restaurar compras e apresentar os detalhes da assinatura.

O Gastô não envia identificadores de produtos ou transações do StoreKit, datas de compra, vencimento ou revogação, preferência de renovação, nem elegibilidade para avaliação gratuita a servidores do desenvolvedor. Se você ativar **Estatísticas de uso**, os relatórios incluem as durações e contagens agrupadas descritas acima, incluindo a opção de cobrança mensal ou anual nas tentativas de compra, sem histórico individual de compras. Os dados das notas fiscais não são enviados à Apple como parte da verificação das assinaturas.

A Apple também pode disponibilizar ao desenvolvedor relatórios de vendas, reembolsos e assinaturas, incluindo um identificador de assinante e o país ou região, para acompanhamento das assinaturas. O tratamento de dados pela Apple, inclusive de informações de conta e pagamento, é descrito em [App Store e Privacidade][app-store-privacy].

## Contato e direitos

### Contato para suporte e sugestões

Você pode enviar sugestões e relatar problemas pelo menu de contato em **Ajustes** ou pelo endereço <support@sogari.cc>. Ao relatar um problema pelo aplicativo, o texto inicial da mensagem inclui o modelo geral do dispositivo, o nome e a versão do sistema e a versão e o número da compilação do Gastô. Você pode revisar e alterar a mensagem antes de enviá-la. O aplicativo não envia o e-mail automaticamente.

Ao receber sua mensagem, teremos acesso ao endereço de e-mail do remetente, ao nome que o serviço de e-mail informar e ao conteúdo e aos anexos que você enviar. Usaremos esses dados para responder, investigar problemas e avaliar sugestões de melhoria do Gastô.

### Como exercer seus direitos

Use o contato de privacidade informado no início desta política para tirar dúvidas ou exercer seus direitos em relação aos dados pessoais tratados pelo controlador. Conforme a LGPD, você pode pedir confirmação de tratamento, acesso, correção, informação sobre compartilhamento e, quando aplicável, bloqueio, anonimização, portabilidade ou exclusão.

Você também pode revogar seu consentimento e apresentar uma petição à Autoridade Nacional de Proteção de Dados (ANPD). [Direitos dos titulares na ANPD][direitos-titulares-anpd]

Caso entre em contato, usaremos os dados que você fornecer para responder e atender ao pedido. Manteremos as mensagens de suporte, sugestões e pedidos de privacidade durante o atendimento e por até 30 dias após o encerramento. Se uma obrigação legal ou uma controvérsia em andamento exigir retenção por mais tempo, conservaremos apenas as informações necessárias pelo prazo aplicável.

Para documentar o histórico de atendimento de pedidos formais, poderemos manter um registro separado com o número do caso, as datas de recebimento e encerramento, o tipo de pedido e a providência tomada. Se for necessário incluir algum dado pessoal nesse registro, ele será mantido apenas enquanto for necessário para comprovar o atendimento ou cumprir uma obrigação legal.

## Atualizações desta política

Atualizaremos esta política quando houver mudança na forma como o Gastô trata seus dados. Se uma nova finalidade depender de consentimento, pediremos sua autorização antes de iniciar o tratamento.

[nota-tecnica-nfce]: https://www.nfe.fazenda.gov.br/Portal/exibirArquivo.aspx?conteudo=NvuzQGYd6E8%3D
[direitos-titulares-anpd]: https://www.gov.br/anpd/pt-br/assuntos/titular-de-dados-1/direito-dos-titulares
[icloud-apps]: https://support.apple.com/pt-br/118225
[icloud-storage]: https://support.apple.com/pt-br/108922
[apagar-apps]: https://support.apple.com/pt-br/101550
[app-store-privacy]: https://www.apple.com/legal/privacy/data/en/app-store/
