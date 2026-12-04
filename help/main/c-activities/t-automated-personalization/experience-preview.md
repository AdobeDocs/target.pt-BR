---
keywords: visualização de experiência, urls de experiências, gerar urls, ver urls de experiências
description: Saiba como usar as URLs de visualização de experiência para atividades do Automated Personalization do Adobe [!DNL Target] para ver o conteúdo da experiência diretamente no site antes que a atividade esteja ativa.
title: Como posso usar os URLS de visualização de experiência nas atividades do Automated Personalization?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 9f329b8a-5f86-4cae-a3be-eed24fa0a9cd
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 39%
---
# Pré-visualizar atividades do Automated Personalization com URLs de visualização da experiência {#experience-preview}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como gerar URLs de visualização de experiência para atividades do **[!UICONTROL Automated Personalization]** para exibir as experiências no seu site antes que a atividade esteja ativa.

>[!ENDSHADEBOX]

As URLs de visualização da experiência podem ser geradas para atividades do [!DNL Target] **[!UICONTROL Automated Personalization]** para ver o conteúdo da experiência diretamente no site antes que a atividade esteja ativa para fins de visualização e controle de qualidade. Os URLs de visualização da experiência ignoram o direcionamento para forçar a visualização de uma experiência específica.

>[!NOTE]
>
>Você pode criar URLs de visualização de experiência para outros tipos de atividades do [!DNL Target]. Mas o processo é um pouco diferente. Para obter mais informações, consulte [Controle de qualidade da atividade.](/help/main/c-activities/c-activity-qa/activity-qa.md#section_1C59BAA247B247BDB125D1BE8EAD4547)

Use URLs de visualização de experiência para compartilhar experiências com membros da equipe e para experiências de controle de qualidade em navegadores e ambientes, sem criar uma atividade de controle de qualidade separada. Este recurso é particularmente útil se um site for complexo ou se as políticas de segurança não permitirem que o site seja visualizado em um simulador.

1. Crie uma [atividade de Personalização automatizada](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) ou clique na atividade para abri-la.

   A atividade não precisa estar inicializada para visualizar uma experiência.

1. Na página Visão geral da atividade, clique nos três pontos verticais e clique em **[!UICONTROL Exibir URLs da experiência]**.

1. Reveja e/ou especifique seus URLs.

   * Se você estiver usando o **[!UICONTROL Visual Experience Composer]** (VEC), a URL padrão especificada para a atividade será inserida automaticamente e um link será gerado para cada experiência na atividade. Você pode alterar este URLS e adicionar outros, se quiser.
   * Se você estiver usando o **[!UICONTROL Experience Composer baseado em formulário]**, nenhuma URL padrão será inserida automaticamente. Se você não tiver criado URLs de visualização de experiência anteriormente, clique em **Adicionar nova URL**. Você deve especificar todos URLs que quer visualizar além de um nome para cada URL.

   Você pode adicionar vários URLs, o que é útil ao executar um teste multipágina ou um teste de modelo e você quer visualizar a atividade em mais de uma página.

   Uma janela modal exibe links para suas experiências no site para obter uma &quot;visualização verdadeira&quot; das experiências fora do VEC do [!DNL Target]. É necessário compartilhar os links da mensagem para compartilhar a visualização. Clicar em um link e copiar o URL resultante da página não funcionará porque o URL contém um parâmetro que só exibe a página corretamente quando você acessa a página pelo link na mensagem. Em vez disso, copie o texto na janela modal e envie o texto inteiro por email para sua equipe.

1. Clique em **[!UICONTROL Gerar tudo]** e em cada experiência para visualizá-la.

   Se você fizer alterações na experiência, gere novos links de visualização para sua equipe, retornando à janela modal e clicando em **Renovar Links** para obter novos links.

   >[!NOTE]
   >
   >Os links de visualização são abertos em novas guias e requer que o bloqueador de pop-ups do seu navegador esteja desativado.

1. Clique no nome de cada experiência para visualizar a atividade.

   A página é aberta, exibindo a atividade.

1. Clique em **[!UICONTROL Concluído]** para retornar ao resumo da atividade.

## Considerações {#example_9F2B333BC63143FF99AE331F57E8BA4C}

**Gerando URLs de Visualização de Experiência**

* O URL de visualização da experiência não é afetado pela divisão de tráfego entre as experiências.
* Direcionamento no nível do público-alvo não afeta a visualização.
* Você pode gerar automaticamente um máximo de 300 URLs de experiência por atividade. Após isso, você deve gerar os URLs manualmente.
* Dependendo do número de experiências, gerar os URLs pode levar até cinco minutos. Não feche a caixa de diálogo ou os URLs gerados serão perdidos.
* Os links de visualização gerados são válidos por dois meses. Após este período, você deve gerar seus URLs de visualização novamente.
* Você deve gerar novamente a qualquer momento que uma experiência é alterada.

**Compartilhando URLs de Visualização de Experiência**

* Você pode visualizar uma experiência mesmo que não faça parte do público-alvo.
* Você pode compartilhar URLs de visualização de experiência com colegas que não têm acesso a [!DNL Adobe Target].

**Exibindo Experiências com URLs de Visualização de Experiência**

* As funções de visualização para qualquer atividade salva, desde que a página não tenha sido alterada.
* O URL de visualização da experiência está disponível independentemente de a atividade estar ativa ou inativa.
* Você não pode visualizar uma experiência com o status **[!UICONTROL Rascunho]**.
* Os relatórios não são afetados pela exibição de URLs de visualização de experiência.

**Solução de problemas de URLs de Visualização de Experiência**

* Se você não conseguir ver a visualização na nova guia (devido ao cache do navegador), tente atualizar duas ou três vezes ou copiar o link e abri-lo em um novo navegador, nova sessão ou no modo privado do navegador.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-preview.md}}
