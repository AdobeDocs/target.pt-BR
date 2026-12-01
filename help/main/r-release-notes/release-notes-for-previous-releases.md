---
keywords: Notas de versão;notas de pré-lançamento;aprimoramentos futuros;correções futuras;recursos futuros;versão futura
description: Veja uma lista de recursos, aprimoramentos e correções incluídos em versões anteriores do Adobe Target.
title: Quais recursos estão incluídos nas versões anteriores?
feature: Release Notes
exl-id: e4d261a1-d3aa-46ea-b1ce-efa76a90dc71
TQID: 'https://experienceleague.adobe.com/cjheajZKokzwCNspfQckh6PHh5ecetdj7vZrrq9IqXw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '6542'
ht-degree: 4%
---
# Notas de versão para versões anteriores

Notas de versão referentes a versões anteriores do [!DNL Adobe Target], incluindo notas de versão para o [!DNL Target Standard/Premium], a plataforma do [!DNL Target] e a biblioteca JavaScript do [!DNL Target] (at.js).

As notas de versão estão listadas em ordem decrescente por mês e ano da versão.

[!BADGE Novo]{type=Positive} marca um novo recurso ou um aprimoramento. Os números de edição, como TGT-12345, são para uso interno [!DNL Adobe].

>[!NOTE]
>
>Consulte [Notas de versão do Target (atual)](/help/main/r-release-notes/release-notes.md) para obter informações sobre as versões do Target para o mês vigente (plataforma e Target Standard/Premium).

## Notas de versão - 2026

## [!DNL Target Standard/Premium] 26.9.8 (30 de setembro de 2026)

### Recursos

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Calculadora de tamanho da amostra</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>A Calculadora de tamanho da amostra ajuda a planejar experimentos antes do lançamento, estimando o tráfego necessário, a duração do teste, o número de experiências ou o efeito mínimo que você pode detectar com confiança. Disponível no menu Atividades, ele usa suas entradas para ajudar a determinar os recursos e o tempo de execução necessários para seu teste.</p>
<p>O recurso de calculadora de tamanho de amostra está disponível no momento como um recurso beta.</p>
<p>Para obter mais informações, consulte a <a href="../c-activities/sample-size-calculator.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Insights de IA</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Os insights de IA fornecem aprendizados de experimento gerados por IA e oportunidades de otimização para atividades de Teste A/B com alocação manual de tráfego. Quando um experimento atinge significância estatística, os insights destacam os atributos da experiência vencedora que provavelmente contribuíram para seu desempenho. As oportunidades sugeridas incluem novas ideias de experiência, hipóteses e orientação de implementação para ajudar a melhorar as taxas de conversão.</p>
<p>O recurso de insights de IA está disponível atualmente como um recurso beta.</p>
<p>Para obter mais informações, consulte a <a href="../c-activities/ai-insights.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

### Melhorias

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Administração] | **Não é possível conceder permissões de IA a usuários**<br> Usuários com acesso de Administrador de Produto e de Administrador de Sistema não puderam conceder permissões de IA a outros usuários. A tentativa de habilitar a permissão de IA resultou em um erro `Unauthorized`, mesmo quando a IA estava habilitada para a organização. | TGT-56261 |

## [!DNL Target Standard/Premium] 26.9.7 (28 de setembro de 2026)


| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Recomendações] | **Erro &quot;Entrada de usuário inválida&quot; no Visual Experience Composer**<br> Ao editar uma atividade do Recommendations no Visual Experience Composer, um erro &quot;Entrada de usuário inválida&quot; apareceu ao tentar salvar e fechar a atividade. |  |


## [!DNL Target Standard/Premium] 26.9.6 (24 de setembro de 2026)

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Loop de redirecionamento infinito ao acessar uma página autenticada por SSO por meio do Visual Experience Composer**<br> Quando uma URL de página carregada no Visual Experience Composer passou por um fluxo de redirecionamento de SSO/logon, o Visual Experience Composer inseriu um loop de redirecionamento infinito e nunca chegou à página desejada. | TGT-56233 |

## [!DNL Target Standard/Premium] 26.9.5 (21 de setembro de 2026)

### Recurso

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Pré-ocultação de conteúdo</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>A pré-ocultação de conteúdo ajuda a reduzir a cintilação da página, ocultando apenas as seções que a personalização do Adobe Target está prestes a alterar, fornecendo uma experiência mais suave enquanto o conteúdo é carregado. Essa abordagem evita ocultar a página inteira e ajuda a minimizar o esforço de implementação quando novas atividades são iniciadas.</p>
<p>Anteriormente lançado com disponibilidade limitada, esse recurso agora está disponível para todos os ambientes (disponibilidade geral).</p>
<p>Para obter mais informações, consulte a <a href="../administrating-target/content-pre-hiding.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

### Melhorias

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Análises para Destino] | O link do relatório do **A4T não foi gerado na interface do usuário do [!DNL Target]**<br> Para atividades do [!DNL A4T], o link do relatório não foi gerado na seção **[!UICONTROL Relatórios]**, mesmo que os dados do relatório subjacente estivessem visíveis na interface do usuário do [!DNL Target] e na interface do usuário do [!DNL Adobe Analytics]. | TGT-56247 |

## [!DNL Target Standard/Premium] 26.9.4 (17 de setembro de 2026)

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | O controle **[!UICONTROL Inserir antes] está inacessível para [!DNL Experience Fragments] no elemento de página que está na parte superior**<br> No Visual Experience Composer, ao selecionar o elemento na parte superior de uma página rolou a página para cima, fazendo com que o controle **[!UICONTROL Inserir antes]** renderize acima do visor visível, onde não pôde ser selecionado. | TGT-55829 |

## [!DNL Target Standard/Premium] 26.9.3 (16 de setembro de 2026)

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Relatório] | **Valores de [!UICONTROL Aumento] e [!UICONTROL Confiança] ausentes em alguns [!DNL A4T Auto-Target] relatórios**<br> Para atividades [!DNL A4T Auto-Target] usando a meta de otimização **[!UICONTROL Maximizar Taxa de Conversão de Visitas]**, a métrica de relatório padrão **[!UICONTROL Minha Métrica Primária]** não foi resolvida corretamente, deixando o **[!UICONTROL Aumento]** e a **[!UICONTROL Confiança]** em branco. | TGT-56137 |
| [!UICONTROL Análises para Destino] | O campo **[!UICONTROL Source de Relatórios] agora é somente leitura para atividades ativas sem acesso de [!DNL Analytics]**<br> Anteriormente, quando o proprietário de uma atividade ativa não tinha acesso a [!DNL Adobe Analytics], o campo **[!UICONTROL Source de Relatórios]** e seu campo relacionado permaneciam editáveis. | TGT-56089 |

## [!DNL Target Standard/Premium] 26.9.2 (8 de setembro de 2026)


| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Recomendações] | A interface do usuário do **[!DNL New]codifica incorretamente as URLs de feed**<br> Ao criar um feed de recomendações a partir de uma URL na nova interface do [!DNL Target], a URL do feed foi codificada incorretamente, causando falha na criação do feed com um erro desconhecido. | TGT-56084 |
| [!UICONTROL Relatório] | **O relatório de Segmentos automatizados não exibe de forma consistente os valores de atributo**<br> O relatório de Segmentos automatizados exibia de forma inconsistente os valores de atributo e intervalos para atividades [!DNL Automated Personalization] e [!DNL Auto-Target]. Alguns segmentos automatizados mostravam apenas o nome do atributo em vez do valor ou intervalo associado. | TGT-55855 |

## [!DNL Target Standard/Premium] 26.9.1 (1º de setembro de 2026)

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Público-alvo] | **A cópia de uma atividade com um público-alvo somente atividade não é salva**<br> Quando uma atividade A/B usa uma regra de público-alvo somente atividade (com escopo local) e uma modificação de Código personalizado, copiá-la e salvar a cópia falha com um erro &quot;IDs de público-alvo inválidas&quot;. | TGT-55785 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] servidor MCP — Ferramentas de recomendações (Beta público)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>O servidor MCP do [!DNL Adobe Target] agora expõe as ferramentas do Recommendations, permitindo listar, inspecionar, criar e atualizar critérios, coleções, designs, promoções e exclusões e pesquisar o catálogo de produtos diretamente no assistente de IA.</p>
<p>Este recurso requer um locatário habilitado para o Recommendations com o <strong>Target Premium</strong>; ele não está disponível em contas que não sejam Premium.</p>
<p>Para obter mais informações, consulte <a href="../c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md">Referência de ferramentas do servidor MCP</a>.</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.8.5 (18 de agosto de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Recomendações | **Filtro de valor nulo para exclusões e coleções**<br> Agora você pode usar os operadores **O valor está presente** e **O valor não está presente** ao definir regras de exclusão e filtros de coleção em [!DNL Recommendations]. | TGT-55790 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Elementos de métricas de cliques não exibidos no editor do VEC após salvar a atividade**<br> Correção de um problema no qual as métricas de cliques configuradas anteriormente não eram exibidas quando você editava as metas e métricas de uma atividade no [!UICONTROL Visual Experience Composer], mesmo que as métricas continuassem a ser rastreadas corretamente nos relatórios de atividades. | TGT-55826 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Mensagem intermitente &quot;Sem modificações&quot; no VEC**<br> Correção de um problema em que o painel **[!UICONTROL Modificações]** exibia intermitentemente &quot;Sem modificações&quot; para modificações existentes em atividades ativas de Direcionamento de experiência. | TGT-55842 |

## [!DNL Target Standard/Premium] 26.8.3 (13 de agosto de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades, ofertas e públicos-alvo | **Edição habilitada para atividades, ofertas e públicos-alvo criados por API/MCP**<br> Atividades, ofertas e públicos-alvo criados por meio da API de Administração [!DNL Adobe Target] e do MCP [!DNL Target] agora podem ser editados na interface do usuário [!DNL Target]. Depois que uma atividade criada pela API é editada na interface, ela é tratada como modificada pela interface. As ações restritas anteriormente, incluindo [!UICONTROL Copiar] e [!UICONTROL Excluir], ficam disponíveis de acordo com suas permissões e o status da atividade. | TGT-55116 |

## [!DNL Target Standard/Premium] 26.8.2 (11 de agosto de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Públicos-alvo | **Não é possível copiar e salvar uma modificação de código personalizado em uma atividade usando um público somente atividade**<br> Correção de um problema em que a cópia de uma atividade que usava um público somente atividade não era salva com um erro &quot;IDs de público inválidas&quot; depois de adicionar uma modificação de código personalizado. | TGT-55785 |
| Localização | **Caracteres multibyte corrompidos na URL da atividade**<br> Correção de um problema em que caracteres multibyte na URL da atividade pareciam corrompidos no [!UICONTROL Visual Experience Composer] e na guia **[!UICONTROL Conflitos]**. | TGT-55708 |
| Localização | **Mensagem de erro não localizada ao abrir um design excluído**<br> Correção de um problema em que o **[!UICONTROL recurso solicitado não foi encontrado]**. A mensagem de erro não foi localizada quando você tentou abrir um design que tinha sido excluído por outro usuário. | TGT-50902 |

## [!DNL Target Standard/Premium] 26.8.1 (4 de agosto de 2026)

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Ícones truncados no painel [!UICONTROL Públicos-alvo de experiência]**<br> Correção de um problema em que os ícones **[!UICONTROL Adicionar]** e expandir/recolher estavam ocultos ou truncados no painel **[!UICONTROL Públicos-alvo]** durante a criação da atividade. | TGT-55372 |

## [!DNL Target Standard/Premium] 26.7.5 (30 de julho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **As estatísticas Bayesianas para [!DNL A/B Test (Manual)] atividades**<br>[!DNL A/B Test (Manual)] agora oferecem suporte às estatísticas Bayesianas como uma alternativa ao teste t de Welch. Escolha a metodologia estatística em [!UICONTROL Metas e configurações]: o relatório de uma atividade Bayesiana mostra métricas de decisão baseadas em probabilidade, como [!UICONTROL Chance de Controlar Batida], e intervalos de credibilidade em vez do intervalo de confiança frequencista. |  |
| Atividades | **[!DNL Customer Journey Analytics]relatórios para [!DNL Auto-Allocate] atividades**<br>[!DNL Auto-Allocate] atividades agora podem usar [!DNL Customer Journey Analytics] como fonte de relatórios, além de [!DNL Target] e [!DNL Adobe Analytics] (A4T). |  |
| [!UICONTROL Visual Experience Composer] (VEC) | **Não é possível selecionar ou modificar as ofertas do HTML na atividade**<br> Correção de um problema em que a adição de determinadas ofertas do HTML ou de Fragmento de experiência a uma atividade causava uma falha do [!UICONTROL Visual Experience Composer], impedindo que as ofertas fossem selecionadas ou modificadas. | TGT-55732 |

## [!DNL Target Standard/Premium] 26.7.4 (23 de julho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Relatório | **O gráfico de taxa de conversão não está disponível para o público móvel específico**<br> Correção de um problema no qual o gráfico [!UICONTROL Taxa de Conversão] não era renderizado para determinados públicos móveis. | TGT-55611 |
| Relatório | **A meta de conversão &quot;Visualizou uma mbox&quot; não funcionava quando selecionada na lista suspensa**<br> Correção de um problema que fazia com que uma mbox fosse selecionada na lista suspensa em [!UICONTROL Metas e configurações] para uma meta de conversão &quot;Visualizou uma mbox&quot; salvasse o nome da mbox incorretamente, impedindo que as conversões fossem gravadas. | TGT-55588 |
| Públicos-alvo | **Problema de layout na página Biblioteca de público-alvo**<br> Correção de um problema de layout que ocorria quando os filtros eram ativados na página [!UICONTROL Biblioteca de público-alvo] enquanto a navegação lateral era recolhida. | TGT-55502 |
| [!UICONTROL Visual Experience Composer] (VEC) | **A versão móvel não carrega corretamente**<br> Correção de um problema em que o [!UICONTROL Visual Experience Composer] não oferecia uma maneira de atualizar, impedindo que a exibição móvel fosse carregada corretamente. | TGT-54408 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Editar ou excluir ações de modificação que não funcionam**<br> Corrigido um problema no qual a edição ou exclusão de uma modificação da exibição [!UICONTROL Editar experiência] não funcionava. | TGT-55250 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Modo de navegação sem resposta após o carregamento da atividade**<br> Correção de um problema no qual o modo de [!UICONTROL Navegação] não respondia em experiências que continham uma modificação, impedindo navegação e criação adicionais. | TGT-55306 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Não é possível selecionar elementos dentro do Salesforce LWC (DOM Sombra)**<br> Correção de um problema em que o [!UICONTROL Visual Experience Composer] não podia selecionar elementos aninhados nos Componentes Web do Salesforce Lightning usando o DOM Sombra, resultando em um erro de &quot;seletor não encontrado&quot;. | TGT-54956 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Ofertas duplicadas apareceram no [!UICONTROL Visual Experience Composer]**<br>Correção de um problema em que as modificações e ofertas apareciam intermitentemente duplicadas na interface do usuário de criação da atividade. | TGT-55685 |
| Administração | **O assistente de geração de conteúdo foi renomeado para [!UICONTROL Gerar conteúdo]**<br>O recurso de geração de conteúdo do &quot;Assistente de IA&quot; foi renomeado para [!UICONTROL Gerar conteúdo] em [!DNL Target] superfícies de interface do usuário. | TGT-55689 |
| Recomendações | **Recomendações baseadas em popularidade usando atributos de perfil**<br>[!DNL Target] agora oferecem suporte ao agrupamento de recomendações de popularidade, Mais Visualizados e Mais Vendidos, dinamicamente por atributos de perfil do visitante, como país, idioma preferencial ou nível de associação. (TAPER-7614) |  |
| Recomendações | **Incompatibilidade de coleção de recomendação entre [!UICONTROL Coleções] e configuração de atividade**<br> Correção de um problema em que uma coleção de [!UICONTROL Recomendações] retornava entidades adicionais não qualificadas quando visualizadas da configuração de atividade em comparação à exibição de [!UICONTROL Recomendações] > [!UICONTROL Coleções]. | TGT-55554 |

## [!DNL Target Standard/Premium] 26.7.2 (16 de julho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Informações incorretas sobre a meta na [!UICONTROL página Visão geral da atividade]**<br> Correção de um problema em que a página [!UICONTROL Visão geral da atividade] para atividades [!DNL Automated Personalization] mostrava metas adicionais em vez da meta de otimização. | TGT-55553 |
| Atividades | **Tela sem resposta ao navegar entre páginas no modo [!UICONTROL Procurar]**<br> Correção de um problema em que a tela ficava sem resposta ao navegar entre páginas no modo [!UICONTROL Procurar]. | TGT-55565 |
| Página inicial | **Alteração na interface do usuário para [!UICONTROL Principais executores] e [!UICONTROL Salvamentos]**<br>Atualização na interface do usuário para os principais executores e salva a experiência. | TGT-54975 |
| Públicos-alvo | **Cadeias de caracteres não localizadas na caixa de diálogo [!UICONTROL Criar Script de Perfil]**<br> Correção de um problema em que as cadeias de caracteres na caixa de diálogo [!UICONTROL Criar Script de Perfil] não foram localizadas. | TGT-51527 |

## [!DNL Target Standard/Premium] 26.7.1 (9 de julho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Exibição de origem inconsistente em [!UICONTROL Atividades], [!UICONTROL Públicos-alvo] e [!UICONTROL Ofertas] páginas**<br> Correção de um problema em que a origem era exibida inconsistentemente nas [!UICONTROL Atividades], [!UICONTROL Públicos-alvo] e [!UICONTROL Ofertas] páginas. | TGT-55247 |
| Atividades | **Alterações na fonte de atividade ao editar via interface**<br> Correção de um problema em que editar uma atividade por meio da interface alterava a fonte de atividade original. | TGT-55248 |
| Públicos-alvo | **Espaço de trabalho padrão incorreto ao editar um público-alvo**<br> Correção de um problema em que o espaço de trabalho padrão estava incorreto após a edição de um público-alvo. | TGT-55510 |
| Relatório | **Falha no download de CSV para relatórios de maio**<br> Correção de um problema em que o download de um relatório CSV para maio falhava. | TGT-55524 |

## [!DNL Target Standard/Premium] 26.6.8 (24 de junho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **O filtro do Source para API e MCP criou recursos**<br> Correção de um problema em que a filtragem por [!UICONTROL API do Adobe Target] ou [!UICONTROL MCP do Adobe Target] não funcionava nas páginas de listagem de atividades, públicos e ofertas. | TGT-55236 |
| Atividades | **Valores de filtro de origem da atividade**<br> Correção de um problema em que o filtro de origem [!UICONTROL API do Adobe Target] ou [!UICONTROL MCP do Adobe Target] não exibia públicos recém-criados pela API. | TGT-55237 |
| Localização | **Cadeias de caracteres não localizadas no modal [!UICONTROL Criar Oferta JSON]**<br> Correção de um problema em que as cadeias de caracteres no modal [!UICONTROL Criar Oferta JSON], incluindo [!UICONTROL Nome] e [!UICONTROL Workspace], não foram localizadas durante a criação da atividade. | TGT-50084 |
| Localização | **Mensagem de notificação do sistema não localizada em uma atividade [!UICONTROL Recommendations]**<br> Correção de um problema em que uma mensagem de notificação do sistema não localizada aparecia ao adicionar recomendações em uma atividade [!UICONTROL Recommendations] baseada em formulário. | TGT-50463 |
| Localização | **Cadeia de caracteres não localizada nas [!UICONTROL Coleções] e [!UICONTROL Exclusões] caixas de diálogo**<br> Correção de um problema em que a cadeia de caracteres &quot;Carga do Item&quot; não estava localizada nas caixas de diálogo [!UICONTROL Coleções] e [!UICONTROL Exclusões] em [!UICONTROL Recomendações]. | TGT-51542 |
| Localização | **Cadeia de caracteres &quot;Aprovador&quot; não localizada na guia [!UICONTROL Públicos-alvo]**<br> Correção de um problema em que a cadeia de caracteres &quot;Aprovador&quot; não estava localizada na coluna [!UICONTROL Workspace] da página [!UICONTROL Biblioteca de Público-Alvo]. | TGT-51751 |

## [!DNL Target Standard/Premium] 26.6.5 (17 de junho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Erro quando uma atividade usa públicos-alvo excluídos na origem**<br> Correção de um problema em que você podia ver um erro indicando que uma atividade usa um ou mais públicos-alvo excluídos na origem. | TGT-55272 |
| [!UICONTROL Analytics for Target] (A4T) | **Relatórios do A4T não visíveis**<br> Corrigido um problema no qual os relatórios do [!UICONTROL Analytics for Target] (A4T) não eram exibidos. | TGT-55432 |

## [!DNL Target Standard/Premium] 26.6.4 (16 de junho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **[!UICONTROL Salvar e Fechar] na interface atualizada [!DNL Target]**<br> Restauração da opção **[!UICONTROL Salvar e Fechar]** na interface atualizada [!DNL Target]. | TGT-55152 |
| Atividades | **URLs de garantia da qualidade na interface do usuário [!DNL Target] atualizada**<br> Correção de um problema em que as URLs de garantia da qualidade não funcionavam corretamente na interface do usuário [!DNL Target] atualizada. ([TGT-55110](https://jira.corp.adobe.com/browse/TGT-55110)) |  |
| Localização | **Formato de porcentagem não localizado nos relatórios de gráfico de visão geral da atividade**<br> Corrigido um problema no qual o formato de porcentagem não estava localizado no gráfico na **[!UICONTROL exibição de gráfico]** na guia **[!UICONTROL Relatórios]** da página **[!UICONTROL Visão geral da atividade]**. | TGT-50100 |
| Localização | **Caracteres japoneses na URL da atividade**<br> Correção de um problema em que os caracteres japoneses na URL da atividade pareciam corrompidos na página **[!UICONTROL Visão geral da atividade]** e na lista de atividades depois que você salvava uma atividade. | TGT-53459 |
| Localização | **Carimbo de data/hora não localizado no nome de atividade padrão**<br> Correção de um problema em que o carimbo de data/hora não estava localizado no título da atividade quando você retinha o nome de atividade padrão durante a criação da atividade. | TGT-53273 |
| [!UICONTROL Recomendações] | **Caracteres multibyte na URL após a criação dos feeds**<br> Correção de um problema em que os caracteres multibyte pareciam corrompidos na URL após a criação dos feeds. | TGT-54793 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.6.3 (11 de junho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Localização | **Primeiro dia da semana não localizado nos modais do Calendário de público-alvo durante a criação da atividade**<br> Correção de um problema em que o primeiro dia da semana não estava localizado no calendário nos modais **[!UICONTROL Criar]**, **[!UICONTROL Editar]** e **[!UICONTROL Duplicar público-alvo]** durante a criação da Atividade. | TGT-50510 |
| Localização | **Formato de porcentagem não localizado nos relatórios de visão geral da atividade**<br> Correção de um problema no qual o formato de porcentagem não estava localizado em uma tabela na guia **[!UICONTROL Relatórios]** da página **[!UICONTROL Visão geral da atividade]**. | TGT-50094 |
| Localização | **Formato de número não localizado na caixa de diálogo [!UICONTROL Criar Critérios]**<br> Correção de um problema em que o formato de número não foi localizado na caixa de diálogo **[!UICONTROL Criar Critérios]** em **[!UICONTROL Recommendations]**. | TGT-52250 |

## [!DNL Target Standard/Premium] 26.6.1 (4 de junho de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **URL de atividade incompleta em [!UICONTROL Visão geral da atividade]**<br>Corrigido um problema no qual a [!UICONTROL Visão geral da atividade] não exibia a URL completa de uma atividade. | TGT-54029 |
| Atividades | **Formato de data não localizado nos Relatórios de atividade**<br> Corrigido um problema no qual o formato de data não estava localizado na guia **[!UICONTROL Relatórios]** quando você escolheu uma opção de **Últimos X dias** na lista suspensa **[!UICONTROL Intervalo de datas predefinido]**. | TGT-51637 |
| Atividades | **Não é possível salvar a Atividade baseada em Formulário com determinados caracteres GB18030 em [!UICONTROL Local]**<br>Correção de um problema em que você não pode salvar uma atividade baseada em formulário quando o campo&#x200B;**[!UICONTROL &#x200B; Local &#x200B;]**&#x200B;continha caracteres GB18030 específicos. | TGT-46980 |
| [!UICONTROL Públicos-alvo] | **Calendário não localizado em Criar fluxo de público-alvo para chinês simplificado e tradicional**<br> Correção de um problema em que o calendário nos campos **[!UICONTROL Início]** e **[!UICONTROL Fim]** dos atributos **[!UICONTROL Período]** não foi localizado nas localidades do chinês simplificado (CHS) e do chinês tradicional (CHT) durante o fluxo Criar público-alvo. | TGT-50619 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Dicas de ferramenta não localizadas no Criador de atividades atualizado**<br> Correção de problemas de localização em que as dicas de ferramentas de informações **[!UICONTROL Refinamentos]** e **[!UICONTROL Conteúdo]** não foram localizadas no Criador de atividades atualizado do [!UICONTROL Visual Experience Composer]. | TGT-53721 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Deslocalizou [!UICONTROL Todos os Visitantes] em [!UICONTROL Públicos-alvo de Experiência]**<br>Corrigiu um problema em que a cadeia de caracteres&#x200B;**[!UICONTROL &#x200B; Todos os Visitantes &#x200B;]**&#x200B;em&#x200B;**[!UICONTROL &#x200B; Públicos-alvo de Experiência &#x200B;]**&#x200B;no painel esquerdo não estava localizada no [!UICONTROL Visual Experience Composer]. | TGT-50086 |
| [!UICONTROL Relatórios] | **Formato de data não localizado na janela [!UICONTROL Criar predefinição]**<br> Correção de um problema em que o formato de data no campo **[!UICONTROL Intervalo de datas]** da janela **[!UICONTROL Criar predefinição]** não estava localizado. | TGT-49239 |
| Localização | **Exibição de caracteres GB18030 em várias áreas**<br> Correção de problemas em que alguns caracteres da Área de Uso Privado eram exibidos incorretamente como letras na interface do usuário do **[!UICONTROL Público-alvo]**, **[!UICONTROL Administração]** > **[!UICONTROL Propriedades]**, configuração de visor móvel e notificações do sistema. | TGT-49622, TGT-49623, TGT-49624, &amp; TGT-49625 |

## [!DNL Target Standard/Premium] 26.5.2 (14 de maio de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Administração | **Validação de Regex para URLs permitidas**<br> Correção de um problema em que expressões regulares inválidas podiam ser inseridas no campo **[!UICONTROL URLs permitidas]** sem a validação adequada. | TGT-55095 |
| Públicos-alvo | **Botões da caixa de diálogo [!UICONTROL Editar Público]**<br> Correção de um problema em que os botões da caixa de diálogo **[!UICONTROL Editar Público]** não são mais renderizados corretamente. | TGT-54638 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] servidor MCP (Beta Público)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] O agora fornece um servidor MCP (Model Context Protocol) que supera operações de experimentação, personalização e relatórios diretamente dentro de qualquer aplicativo compatível com MCP. Com essa integração, os profissionais de marketing e técnicos podem inspecionar testes A/B, analisar relatórios de desempenho e explorar públicos e ofertas, tudo usando prompts em linguagem natural, em vez de navegar em várias telas de interface do usuário ou gravar consultas na API REST do [!DNL Adobe Target]. Este recurso está disponível atualmente no <strong>Claude Web</strong>, <strong>Claude Desktop</strong>, <strong>Claude Code</strong>, <strong>Cursor</strong> e <strong>ChatGPT</strong>.</p>
<p>Esse recurso está disponível para todos os clientes no Public Beta.</p>
<p>Para obter mais informações, consulte [[!DNL Adobe Target] servidor MCP](../c-integrating-target-with-mac/mcp/target-mcp.md).</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.5.3 (21 de maio de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Página [!UICONTROL Novidades] | **Nova [!UICONTROL Página de novidades]**<br> Adição de uma nova página **[!UICONTROL Novidades]** na interface do usuário do [!DNL Adobe Target] para ajudá-lo a descobrir os recursos, aprimoramentos e atualizações mais recentes sem sair do produto. | TGT-55137 |
| Atividades | **Experiência incorreta selecionada ao editar o Direcionamento em [!UICONTROL atividades do Automated Personalization]**<br> Correção de um problema em que a experiência errada podia ser selecionada durante a edição da etapa **[!UICONTROL Direcionamento]** em uma atividade do [!UICONTROL Automated Personalization] (AP). | TGT-55176 |
| Atividades | **Data anterior ao fechar uma atividade agendada**<br> Correção de um problema que impedia a seleção de uma data anterior para fechar uma atividade agendada. | TGT-55163 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.5.1 (7 de maio de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **[!UICONTROL Modo de Exibição de Gráfico] fora de sincronia com a tabela e o download**<br> Corrigido um problema no qual os relatórios de atividade podiam mostrar métricas ausentes ou zero na **[!UICONTROL Modo de Exibição de Gráfico]** para alguns intervalos de datas, mesmo que a **[!UICONTROL Modo de Exibição de Tabela]** e o relatório baixado ainda mostrassem os valores corretos. | TGT-54998 |
| [!UICONTROL Públicos-alvo] | **A lista de uso do público-alvo não foi totalmente renderizada**<br> Correção de um problema no qual a seção **[!UICONTROL Uso]** nos detalhes do público-alvo poderia exibir apenas um subconjunto de atividades mapeadas, mesmo quando atividades adicionais estivessem associadas a esse público-alvo. | TGT-55094 |
| [!UICONTROL Administração] | **Confirmação mais clara para ofuscação de IP do último octeto**<br> Ao alterar **[!UICONTROL Ofuscar endereços IP de visitantes]** para **[!UICONTROL Último octeto]** em **[!UICONTROL Administração]** > **[!UICONTROL Implementação]**, a caixa de diálogo de confirmação agora explica que [!DNL Target] oculta o último octeto do endereço IP do visitante. | TGT-44821 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Página em branco ou incompleta com o Enhanced Experience Composer (EEC)**<br> Correção de um problema em que o [!UICONTROL Visual Experience Composer] poderia falhar ao carregar o site no editor quando o **[!UICONTROL Enhanced Experience Composer]** fosse habilitado. | TGT-54576 |

## [!DNL Target Standard/Premium] 26.4.4 (28 de abril de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Erro com o filtro de Público-alvo nos Relatórios**<br> Correção de um problema em que a alteração do filtro de público-alvo em **[!UICONTROL Metas e Configurações]** causava um erro na seção Relatórios da interface do usuário [!DNL Target]. | TGT-55006 |
| Atividades | **Classificar atividades por prioridade**<br> A classificação por prioridade foi adicionada na lista de atividades com o cabeçalho de coluna **[!UICONTROL Prioridade]**, com ordem crescente e decrescente consistente com outras colunas classificáveis. | TGT-54948 |
| Atividades | **Propriedades de atividade adicionais não mantidas após o salvamento**<br> Correção de um problema em que determinadas **[!UICONTROL Propriedades]** seleções não persistiam após salvar e reabrir uma atividade. | TGT-53889 |
| Localização | **Rótulos japoneses para [!UICONTROL Entrega de página] operadores de regra**<br> Corrigidas cadeias de caracteres ilegíveis ou corrompidas para rótulos de operador de regra de entrega de página na interface do usuário japonesa. | TGT-53097 |
| APIs | **Suporte à API [!DNL GraphQL] de relatórios para `segmentId`**<br>Adicionado `segmentId` à API [!DNL GraphQL] de relatórios. | TGT-55021 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Modificações mostradas na experiência errada no editor**<br> Correção de um problema em que uma exclusão ou outra modificação poderia aparecer na experiência errada após alternar entre experiências no [!UICONTROL Visual Experience Composer]. | TGT-54955 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Modificações removidas ao excluir a inserção HTML**<br> Correção de um problema em que a exclusão do bloco **[!UICONTROL HTML]** extra adicionado com **[!UICONTROL Inserir antes]** ou **[!UICONTROL Inserir depois]** também removia uma modificação vinculada que não tinha seletor de CSS. | TGT-54530 |

## [!DNL Target Standard/Premium] 26.4.3 (9 de abril de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Localização ausente de algumas atividades**<br> Correção de um problema em que a **[!UICONTROL Localização]** estava ausente de algumas atividades. | TGT-54951 |
| Atividades | **Ordem da coluna de métricas de relatório**<br> A interface [!DNL Target] atualizada permite que as métricas de relatório sejam reordenadas sem limpar a seleção completa e adicionar novamente as métricas em sequência. Anteriormente, os usuários precisavam desmarcar todas as métricas e selecioná-las novamente na ordem desejada, o que era demorado quando muitas métricas eram ativadas e ao ajustar a posição da coluna para limitar a rolagem horizontal. | TGT-53044 |

<!--
|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.4.2 (7 de abril de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Código personalizado preservado quando aplicado a exibições adicionais**<br> Correção de um problema em que o código personalizado aplicado a uma **[!UICONTROL Exibição]** poderia ser removido quando outro **[!UICONTROL Exibição]** fosse adicionado ou salvo na mesma **[!UICONTROL Atividade]**. | TGT-53933 |

## [!DNL Target Standard/Premium] 26.4.1 (2 de abril de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Atributos de público-alvo visíveis na exibição Atividades**<br> Correção de um problema em que os detalhes da regra de público-alvo exibidos de uma **[!UICONTROL Atividade]** não exibiam determinados atributos exibidos ao abrir o mesmo público-alvo na seção **[!UICONTROL Públicos-alvo]**. | TGT-54742 |
| Atividades | **Exportar CSV na página de lista de atividades**<br> Adição de uma ação **[!UICONTROL Exportar CSV]** para que você possa exportar listas de atividades da interface do usuário, inclusive quando os filtros forem aplicados, sem depender exclusivamente de APIs para exportações de rotina. | TGT-51466 |
| Atividades | **Modificações de experiência sinalizadas quando seletores não são encontrados**<br> As modificações de experiência agora executam uma verificação de existência de seletor; quando um seletor não é encontrado na página, a modificação é sinalizada como inválida. | TGT-54815 |
| Atividades | **[!UICONTROL Atividades de personalização automatizada]**<br> Correção de problemas de interface e carregamento de atividades que impediam os usuários de criar, editar ou gerenciar atividades de Personalização automatizada de maneira confiável, o que bloqueava a configuração da campanha e atrasava os casos de uso de personalização. | TGT-54421 |
| Públicos-alvo | **Nome e descrição do público-alvo visíveis ao criar públicos-alvo a partir de uma atividade**<br> Correção de um problema em que os campos **[!UICONTROL Nome]** e **[!UICONTROL Descrição]** do público-alvo não se destacavam claramente ao criar ou editar um público-alvo a partir do fluxo de atividade, em comparação à criação do público-alvo diretamente em **[!UICONTROL Públicos-alvo]**. | TGT-54837 |
| Insights | **[!UICONTROL Atividades em tempo real] com Insights**<br> Correção de um problema em que a métrica **[!UICONTROL Atividades em tempo real]** no painel de Insights podia relatar um total maior do que o número de atividades que apareciam em tempo real em **[!UICONTROL Todas as atividades]**. | TGT-54788 |
| Recomendações | **Listas de ID longas em [!UICONTROL Exclusões globais]**<br>Correção de um problema em que a colagem ou inserção de uma longa lista de IDs em&#x200B;**[!UICONTROL &#x200B; Exclusões Globais &#x200B;]**&#x200B;poderia ser truncada na interface atualizada em comparação com a herdada, causando uma lista de exclusão incompleta. | TGT-54422 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Indicador de status do Enhanced Experience Composer (EEC) no [!UICONTROL Visual Experience Composer]**<br>O indicador EEC indica se o Enhanced Experience Composer está habilitado. Sua apresentação foi revisada para não se parecer mais com um botão interativo, pois serve apenas como uma exibição de status não interativa. | TGT-54828 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Painel esquerdo recolhível no [!UICONTROL Visual Experience Composer]**<br>O painel esquerdo agora pode ser recolhido enquanto uma atividade estiver aberta para edição. Isso melhora o acesso a&#x200B;**[!UICONTROL &#x200B; Componentes &#x200B;]**&#x200B;e&#x200B;**[!UICONTROL &#x200B; Propriedades &#x200B;]**&#x200B;para atividades que incluem vários públicos e páginas, inclusive em exibições menores. | TGT-54269 |

## [!DNL Target Standard/Premium] 26.3.7 (26 de março de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Públicos-alvo | **Precisão do rótulo de origem do público-alvo na interface de Públicos-alvo**<br> Correção de um problema em que públicos-alvo provenientes do destino do Adobe Target v2 no Adobe Experience Platform podiam aparecer com **Adobe Experience Cloud** como origem em vez de **Adobe Experience Platform**. Essa atualização melhora a consistência do rótulo de origem ao filtrar e revisar públicos. | TGT-54802 |

## [!DNL Target Standard/Premium] 26.3.6 (23 de março de 2026)

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Tela cinza intermitente após a autenticação na nova interface do Visual Experience Composer**<br> Correção de um problema em que os usuários podiam ver uma tela cinza intermitentemente após entrarem no novo Visual Experience Composer, que impedia mais edições. Essa atualização melhora a confiabilidade do carregamento pós-autenticação. | TGT-54626 |

## [!DNL Target Standard/Premium] 26.3.4 (19 de março de 2026)

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Seleção do modo de Design/Navegação visível no editor da Web do Visual Experience Composer**<br> Essa correção resolve um problema em que a alternância entre os modos de Design, Navegação e Visualização funcionava corretamente, mas o modo ativo não era claramente indicado na interface. O modo selecionado agora está visivelmente realçado para que você possa ver em qual modo está. | TGT-54790 |
| [!UICONTROL Visual Experience Composer] (VEC) | **As URLs de rede privada no Visual Experience Composer (Chrome)**<br> Chrome podem bloquear páginas em uma rede privada, a menos que o acesso à rede local seja permitido. O **[!UICONTROL Visual Experience Composer]** agora solicita essa permissão no enquadramento que a Experience Cloud usa, para que o Chrome possa mostrar um prompt de permissão em vez de falhar silenciosamente. Após permitir o acesso, URLs internos podem ser carregados no VEC quando o ambiente permitir. | TGT-54346 |

## [!DNL Target Standard/Premium] 26.3.2 (10 de março de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **As alterações na experiência da oferta direta não foram salvas**<br> Essa correção resolve um problema em que as modificações feitas nas ofertas diretas dentro de uma experiência de atividade não eram salvas. Anteriormente, quando os usuários abriam uma oferta direta, faziam alterações e as salvavam, as alterações apareciam refletidas inicialmente, mas eram perdidas ao reabrir a oferta. A correção garante que as alterações nas ofertas diretas sejam salvas corretamente e persistam quando a oferta for reaberta. | TGT-54653 |
| Implementação | **Adicionar alternância de gerenciamento de cintilação na tela Implementação**<br> Uma nova alternância foi adicionada à tela [!UICONTROL Implementação] para controlar a habilitação da configuração de gerenciamento de cintilação. Essa opção permite que os administradores configurem o gerenciamento de cintilação diretamente na tela de Implementação. | TGT-52247 |
| Visão geral | **Mostrar nome completo do público-alvo e da experiência na página Visão geral**<br> Este aprimoramento atualiza a página [!UICONTROL Visão geral] para exibir o nome completo dos públicos-alvo e experiências. Anteriormente, os nomes longos eram truncados e não eram totalmente visíveis, exigindo que os usuários clicassem três vezes para selecionar todo o texto e ver o nome completo. A atualização garante que os nomes completos de público-alvo e experiência estejam visíveis, facilitando para os usuários a identificação e a análise das configurações de atividade. | TGT-53323 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Alterações de VEC não refletidas em sites que usam o DOM de Sombra (Salesforce Lightning Web Components)**<br> Essa correção soluciona um problema em que as alterações feitas no Adobe Target (como alterações de cores do CTA) não eram salvas ou refletidas no site ativo de sites baseados no Salesforce que usam o LWC (Lightning Web Components). O CMS não aceitava atualizações de atividades do Target e esse problema ocorria consistentemente em testes A/B e outros tipos de atividades. | TGT-54059 |

### [!DNL Target Standard/Premium] 26.3.1 (3 de março de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Código personalizado perdido ao ser aplicado a modos de exibição adicionais**<br> Essa correção resolve um problema em que o código personalizado aplicado a um modo de exibição era perdido ao adicionar e aplicar código personalizado a um modo de exibição adicional. Anteriormente, quando os usuários aplicavam o código personalizado a várias exibições em uma atividade, o código personalizado aplicado anteriormente desaparecia. A correção garante que o código personalizado seja preservado corretamente em todas as exibições ao aplicar modificações a exibições adicionais. | TGT-54230 |
| Critérios | **A regra &#39;Entre&#39; do Parâmetro de Perfil não é salva nos critérios**<br> Essa correção resolve um problema em que as regras de critério que usam o operador **Entre** para parâmetros de perfil não eram salvas corretamente. Anteriormente, quando os usuários configuravam uma regra com o operador **Entre** e inseriam valores de intervalo, os critérios pareciam ser salvos com êxito, mas a regra desaparecia ao reabrir ou editar os critérios. A correção garante que as regras **Entre** sejam salvas corretamente e persistam quando os critérios forem reabertos. | TGT-54498 |
| Insights | **Alterar posição da página de Insights após todas as atividades**<br> A posição da **página de Insights** foi atualizada para aparecer após a página **Todas as Atividades** na navegação. A página Todas as atividades agora é a página padrão do aplicativo do Target. | TGT-54672 |
| Navegação | **Tornar a navegação à esquerda recolhível**<br> A navegação à esquerda agora é recolhível e expansível para todas as guias. Quando recolhidos, os ícones são exibidos com dicas de ferramentas. Quando expandidos, os ícones e o texto são mostrados. Esse aprimoramento fornece aos usuários mais espaço na tela quando necessário, além de manter o acesso rápido às opções de navegação. | TGT-54608 |
| [!UICONTROL Visual Experience Composer] (VEC) | **ExperienceEditorType padrão como &quot;visual&quot; quando o back-end retorna nulo**<br> Essa correção soluciona um problema em que o valor `experienceEditorType` era retornado como nulo em alguns cenários, causando um comportamento não intencional na interface do usuário em que o tipo de editor não foi inicializado corretamente. | TGT-54690 |

### [!DNL Target Standard/Premium] 26.2.2 (16 de fevereiro de 2026)

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Visual Experience Composer] (VEC) | **Não é possível adicionar imagens às atividades - Erro desconhecido**<br> Essa correção resolve um problema em que os usuários encontravam um &quot;Erro desconhecido&quot; ao tentar adicionar ou substituir imagens nas atividades. O problema estava relacionado a falhas de sincronização e autenticação de URL do Scene7. A correção garante que as imagens possam ser adicionadas e substituídas corretamente no Visual Experience Composer. | TGT-54137 |

### [!DNL Target Standard/Premium] 26.2.1 (8 de fevereiro de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Propriedades | **O token de propriedade não é adicionado novamente automaticamente após a remoção**<br> Essa correção aborda um problema em que os tokens de propriedade desmarcados pelos usuários eram adicionados novamente automaticamente durante a edição de uma atividade. Anteriormente, quando os usuários removiam uma propriedade detectada automaticamente e navegavam entre etapas, o sistema reintroduzia a propriedade removida sem qualquer alerta ou prompt, resultando na ativação de atividades em propriedades inesperadas. A atualização garante que, uma vez removido, o token de propriedade permaneça removido durante todas as edições e navegações subsequentes. | TGT-54040 |

### [!DNL Target Standard/Premium] 26.1.2 (30 de janeiro de 2026)

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Painel do Adobe Target Insights</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>O Adobe Target agora inclui um novo painel de insights que fornece uma visualização de alto nível de como sua organização está usando o Target para experimentação e personalização. O painel exibe as principais métricas, como atividades ativas, atividades ativas e modificadas, atividades concluídas, atividades publicadas e atividades de teste A/B. Use o seletor de intervalo de tempo para explorar tendências em diferentes períodos, incluindo uma visualização de recapitulação para 2025. Esse painel permanece disponível como uma maneira contínua de rastrear a adoção e a atividade ao longo do tempo.</p>
<p>Consulte o <a href="/help/main/c-activities/insights-dashboard.md">Painel do Adobe Target Insights</a></p>
</td>
</tr>
</tbody>
</table>

| Área | Alteração | Problema |
|---|---|---|
| Administração | **O recurso de gerenciamento de URLs**<br> Um novo recurso de gerenciamento &quot;URLs&quot; foi adicionado à seção [!UICONTROL Administração] para gerenciar padrões de URL de oferta remota permitidos. Esse recurso inclui a capacidade de exibir URLs classificados em uma tabela, pesquisar e filtrar URLs, adicionar novos URLs por meio de uma caixa de diálogo modal e excluir URLs com confirmação. O recurso ajuda os clientes a controlar quais URLs podem ser usados para ofertas remotas, melhorando a segurança e a conformidade. | TGT-54486 |
| Insights | **O suporte para filtragem por createdAt e modifiedAt no GraphQL**<br> O suporte para filtrar atividades pelos campos de data `createdAt` e `modifiedAt` foi adicionado à API do GraphQL. Esse aprimoramento permite a filtragem precisa na interface do Target, reduz o processamento de dados do lado do cliente e elimina a necessidade de várias chamadas de API para recuperar dados de atividade filtrados. | TGT-54499 |


### [!DNL Target Standard/Premium] 26.1.1 (segunda-feira, 18 de janeiro de 2026)

| Área | Alteração | Problema |
|---|---|---|
| Atividades | **Não é possível copiar a atividade - entrada de usuário inválida**<br> O problema que fazia com que os usuários vissem um erro &quot;entrada de usuário inválida&quot; inútil ao copiar uma atividade foi corrigido. Anteriormente, quando uma atividade era duplicada, suas atribuições de propriedade específicas do espaço de trabalho não eram preservadas, fazendo com que o back-end rejeitasse a solicitação de salvamento porque ABActivity requer pelo menos uma propriedade pertencente a um espaço de trabalho não padrão. Essa incompatibilidade acionou um erro genérico na interface do usuário, deixando os usuários sem orientação. A correção garante que as atribuições de espaço de trabalho sejam retidas corretamente durante as operações de cópia, permitindo que os usuários salvem a atividade copiada sem modificação e evitando erros de validação enganosos. | TGT-54282 |
| Atividades | **Habilitar coluna de espaço de trabalho na oferta do editor da Web**<br> Essa atualização soluciona a confusão do cliente causada por ofertas da [!UICONTROL Workspace Padrão] que aparecem em outros espaços de trabalho dentro do Editor da Web. Embora esse comportamento esteja funcionando como planejado, as ofertas do [!UICONTROL Workspace padrão] estão intencionalmente visíveis em todos os espaços de trabalho, os clientes relataram que a interface do usuário não deixou a origem do espaço de trabalho clara, especialmente ao criar atividades em um espaço de trabalho não padrão, como &quot;Aprovadores&quot;. Para melhorar a clareza, a coluna [!UICONTROL Workspace] foi habilitada na lista de ofertas do Editor da Web, permitindo que os usuários distingam facilmente a qual espaço de trabalho cada oferta pertence e evitando interpretações incorretas das ofertas adicionais exibidas. | TGT-54138 |
| Atividades | **Links com target=&quot;_blank&quot; aberto em uma nova guia**<br> Essa correção resolve um problema em que os sites criados contendo links com ~target=&quot;_blank&quot;~ abririam em uma nova guia do navegador quando clicados no modo [!UICONTROL Procurar], interrompendo a experiência de visualização no editor. O comportamento ocorreu porque os atributos de link nativo da página criada não estavam sendo interceptados pelo JavaScript inserido na extensão, ao contrário da interface herdada, em que os elementos de ancoragem foram transformados e seus destinos foram substituídos para manter a navegação dentro do editor. A atualização garante que os links que usam ~target=&quot;_blank&quot;~ agora sejam manipulados corretamente no Editor da Web, para que não abram mais guias externas durante a criação. | TGT-54134 |
| Atividades | **Aviso de desseleção de propriedade**<br> Essa atualização apresenta um aviso visual para informar claramente aos usuários quando eles desmarcam uma propriedade detectada automaticamente no Editor de atividades. Anteriormente, a remoção de uma propriedade detectada automaticamente não fornecia nenhuma indicação de que a propriedade seria excluída permanentemente, o que poderia levar à perda acidental da configuração de direcionamento. A correção adiciona um ícone de aviso, consistente com o comportamento na interface herdada, para notificar os usuários que desmarcar a propriedade a remove da atividade. | TGT-54121 |
| Atividades | A lista suspensa de **[!UICONTROL Espaços de Trabalho] está limitada a 20 na seção [!UICONTROL Usuários]**<br> Essa correção resolve um problema em que a lista suspensa de [!UICONTROL Espaços de Trabalho] na seção [!UICONTROL Administração] > [!UICONTROL Usuários] exibia apenas 20 espaços de trabalho, mesmo quando um usuário tinha acesso a muito mais. A chamada subjacente do GraphQL para `licenseGroups` também foi limitada a 20 resultados, fazendo com que a interface do usuário mostrasse uma lista incompleta apesar de o usuário ter acesso a mais espaços de trabalho na organização. A atualização remove esse limite rígido para que o conjunto completo de espaços de trabalho disponíveis agora seja retornado e exibido corretamente. | TGT-53820 |
| Atividades | **Correção de um problema em que o modal de ofertas não mostrava a coluna do espaço de trabalho**<br> Correção de um problema em que o modal de ofertas não exibia a coluna do espaço de trabalho na interface do usuário atualizada. Isso causou confusão para os clientes porque as ofertas da [!UICONTROL Workspace Padrão] apareciam junto com as ofertas do espaço de trabalho selecionado, sem nenhuma indicação de sua origem. A coluna espaço de trabalho agora está ativada para que os clientes possam identificar claramente a qual espaço de trabalho cada oferta pertence. | TGT-52320 |
| Propriedades | **A edição de atividades não deve adicionar uma propriedade detectada automaticamente se já tiver sido removida**<br> Essa correção soluciona um problema em que a edição de uma atividade reintroduziria automaticamente uma propriedade detectada automaticamente que o usuário havia removido anteriormente. Ao reabrir uma atividade para edição, o sistema restaurou incorretamente a propriedade removida, gerando comportamento inconsistente e confusão na [!UICONTROL Lista de Propriedades]. A atualização garante que, uma vez removida, a propriedade detectada automaticamente permanecerá removida durante todas as edições subsequentes e não reaparecerá, a menos que o usuário a adicione explicitamente de volta. | TGT-54182 |
| Propriedades | **Não adicionar propriedades detectadas automaticamente se já tiverem sido removidas**<br> Essa correção garante que, uma vez que um usuário remova manualmente uma propriedade detectada automaticamente de uma atividade, o sistema não a reintroduza mais durante a navegação subsequente no editor de atividades. Anteriormente, se um usuário desmarcasse uma propriedade detectada automaticamente, movesse para a etapa [!UICONTROL Direcionamento] e retornasse para [!UICONTROL Experiências], o editor preencheria novamente a propriedade removida com base na lista detectada automaticamente armazenada na fatia de estado do Editor de atividades. A lógica atualizada agora compara as propriedades detectadas automaticamente com as propriedades atuais na fatia ~ActivityState~ e impede a readição de qualquer propriedade detectada automaticamente que o usuário já tenha removido. Isso resulta em um comportamento consistente nas etapas e respeita a intenção do usuário. | TGT-54181 |
| Propriedades | **Adicionar texto detectado automaticamente à lista de propriedades**<br> Este aprimoramento atualiza a [!UICONTROL Lista de Propriedades] para rotular claramente qualquer propriedade que tenha sido detectada automaticamente pelo sistema. Quando uma propriedade detectada automaticamente também está presente na [!UICONTROL Lista de Propriedades] visível para o usuário, ela agora exibe o texto &quot;(Detectado Automaticamente)&quot; ao lado de seu nome, usando o valor armazenado no estado ~ActivityEditorSlice~. Isso espelha o comportamento da interface herdada e ajuda os usuários a distinguir facilmente entre as propriedades selecionadas manualmente e as propriedades identificadas automaticamente. | TGT-54120 |
| Propriedades | **Adicionar [!UICONTROL Propriedades] detectadas automaticamente ao estado**<br> Essa atualização garante que o estado ~ActivityEditorSlice.ExperienceEditor~ mantenha consistentemente uma lista atualizada de todas as IDs de propriedades detectadas automaticamente transmitidas do Editor da Web para a guia Atividade [!UICONTROL Experiências]. Cada vez que o usuário navega para a guia [!UICONTROL Experiências], o estado é atualizado com qualquer propriedade recém-detectada, evitando duplicatas, garantindo um rastreamento preciso e um comportamento downstream confiável. | TGT-54119 |
| Recomendações | O menu suspenso **[!UICONTROL Ambiente] mostra apenas 100 resultados**<br> Esta correção aborda uma limitação em que os clientes com mais de 100 ambientes só podem ver as primeiras 100 entradas no menu suspenso [!UICONTROL Ambiente] no [!UICONTROL Recommendations]. A consulta subjacente do GraphQL (~getEnvironmentsV2~) foi paginada com um tamanho de página codificado de 100, fazendo com que a interface exiba apenas uma lista parcial, mesmo quando houver páginas adicionais disponíveis. Para clientes que têm mais de 100 ambientes, esse problema resultou na ausência de opções e em uma experiência de seleção incompleta. A atualização aumenta o limite para que todos os ambientes sejam retornados e exibidos, garantindo visibilidade total independentemente da contagem do ambiente. | TGT-53903 |
| Relatórios | **Correção de um problema em que a seta [!UICONTROL Relatórios] não indicava claramente colunas expansíveis**<br> Correção de um problema em que a tabela de relatórios não mostrava claramente que colunas adicionais poderiam ser expandidas na interface atualizada. Uma dica de ferramenta que desapareceu foi adicionada à seta de [!UICONTROL Relatórios] próxima aos cabeçalhos da coluna para ajudar os clientes a entenderem que mais colunas estão disponíveis. | TGT-53479 |
| Exibições | **Não é possível excluir modificações aplicadas a exibições**<br> Essa correção resolve um problema em que os usuários não conseguiam excluir modificações em uma atividade, a menos que a modificação tivesse sido reaplicada a exibições adicionais. Ao editar uma atividade (por exemplo, ID de atividade 302467), as tentativas de excluir qualquer modificação não tinham efeito, impedindo que os usuários removessem alterações indesejadas. No entanto, uma vez que uma modificação foi reaplicada usando &quot;Aplicar a mais exibições&quot; e atribuída a um evento `Page Load`, a exclusão funcionou repentinamente como esperado. | TGT-54088 |
| [!UICONTROL Visual Experience Composer] (VEC) | O nome do **[!UICONTROL Fragmento de experiência] foi truncado na nova interface do VEC**<br> | TGT-54312 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Não é possível usar as [!UICONTROL Configurações Avançadas] para a métrica [!UICONTROL Receita]**<br> Essa correção resolve um problema em que os usuários encontraram um erro 403 de &quot;Acesso negado&quot; ao configurar as [!UICONTROL Configurações Avançadas] para a métrica [!UICONTROL Receita] em [!UICONTROL Metas e Configurações]. O problema ocorria ao adicionar uma condição de dependência vinculada à meta principal; o back-end exigia incorretamente o privilégio do editor mesmo para usuários que já tinham permissões suficientes para criar e editar atividades. Como resultado, ocorreu uma falha ao salvar a atividade apesar da configuração válida. A atualização corrige a verificação de permissão para que os usuários com acesso apropriado possam adicionar com êxito as dependências da métrica Receita sem acionar um erro de recurso proibido. | TGT-54092 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Correção de um problema no qual o botão Adicionar não se aplicava às imagens selecionadas**<br> Correção de um problema que impedia os clientes de adicionar determinadas imagens ao selecionar ou atualizar uma imagem no processo de criação de atividade. Quando os clientes pesquisavam ativos específicos, por exemplo, as imagens retornadas ao pesquisar por &quot;ipp&quot;, ao clicar no botão [!UICONTROL Adicionar], não aplicavam a imagem selecionada e nenhuma modificação era criada. A seleção de outras imagens, como `Homepage-banner-1-moz.jpg`, continuou a funcionar conforme esperado. Essa atualização garante que todas as imagens válidas possam ser aplicadas de forma consistente na interface atualizada. | TGT-53610 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Correção de um problema em que a exclusão de uma condição de URL redefinia a configuração da métrica de meta**<br> Correção de um problema em que a remoção de uma única condição de URL na métrica [!UICONTROL Meta] fazia com que toda a configuração fosse redefinida na interface atualizada. Quando os clientes tentaram excluir uma condição de URL salva em [!UICONTROL Conversão] > [!UICONTROL Visualizou uma Página], o tipo de meta alternou inesperadamente para [!UICONTROL Visualizou uma Mbox] e todas as configurações definidas anteriormente foram removidas. Essa atualização garante que somente a condição de URL selecionada seja excluída e que todas as configurações de meta restantes permaneçam intactas. | TGT-53271 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Correção de um problema em que a pesquisa não pesquisava subpastas**<br> Correção de um problema em que a pesquisa de ofertas não retornava resultados de subpastas na interface atualizada. Os clientes só poderiam encontrar uma oferta se navegassem manualmente para a pasta em que ela estava armazenada, tornando o comportamento da pesquisa inconsistente com os recursos da API. A pesquisa agora é compatível com a pesquisa recursiva de pastas para que os clientes possam localizar ofertas sem precisar abrir cada pasta individualmente. | TGT-51954 |
