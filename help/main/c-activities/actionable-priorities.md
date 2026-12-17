---
keywords: atividades;prioridades acionáveis;sinais;Colaborador;em risco;pronto para decisão;tendência ao vencedor;candidatos a teste;limpeza
description: Saiba como usar prioridades acionáveis no Adobe Target para encontrar os testes A/B, locais e públicos-alvo que precisam de uma decisão ou ação e como diagnosticá-los com um colaborador.
title: Prioridades acionáveis
feature: Activities
role: User
level: Beginner
source-git-commit: 1380dfccf4f09fe66e5ff00072d43a6cc24cf69f
workflow-type: tm+mt
source-wordcount: '1803'
ht-degree: 0%
---
# Prioridades acionáveis {#actionable-priorities}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar **[!UICONTROL Prioridades acionáveis]** para revisar os sinais que o [!DNL Adobe Target] gera sobre seus testes, locais e públicos-alvo ao vivo, e como diagnosticá-los com o Co-worker.

>[!ENDSHADEBOX]

O recurso **[!UICONTROL Prioridades acionáveis]** centraliza as situações na sua conta [!DNL Target] que exigem uma decisão ou uma ação, o que elimina a necessidade de examinar cada atividade individualmente. Diariamente, o [!DNL Target] analisa os dados da sua conta e gera um sinal para cada situação detectada. Cada sinal é exibido como um cartão que descreve a situação e recomenda a próxima etapa.

Para acessar este menu, selecione **[!UICONTROL Atividades]** > **[!UICONTROL Prioridades acionáveis]**.

![](assets/actionable-priorities-1.png)

## [!UICONTROL Precisa de atenção]

A guia **[!UICONTROL Precisa de atenção]** ajuda a monitorar os testes ao vivo sem revisar cada relatório. Duas situações custam conversões ou tráfego. Quando um teste já tem uma experiência vencedora, mas continua a dividir o tráfego, parte de seus visitantes ainda vê as experiências que convertem menos. Quando um teste recebe muito pouco tráfego pelo seu número de experiências, ele pode nunca alcançar um resultado conclusivo, e o tráfego que recebe não traz nenhum aprendizado. Essa guia identifica esses testes, para que você possa implantar a experiência vencedora, ajustar o teste ou modificar sua alocação de tráfego.

![](assets/actionable-priorities-2.png)

Cada ensaio em tempo real é avaliado em função dos seguintes sinais:

* [Decisão pronta](#decision-ready) para um teste que tenha uma experiência vencedora.
* [Tendência para o vencedor](#trending-to-winner) para um teste cuja experiência principal se aproxima do limite de confiança.
* [Em risco](#at-risk) para um teste que provavelmente não produzirá um resultado conclusivo.

Cada teste recebe no máximo um desses sinais.

Os sinais desta guia aplicam-se apenas aos seguintes testes A/B:

* Testes A/B manuais que estão ativos, que foram ativados pela primeira vez há pelo menos 14 dias e que não têm uma data final ou uma data final no futuro.
* Testes que usam o método estatístico [!DNL Target] padrão. Os testes que usam relatórios Bayesianos são excluídos.
* Testes com uma métrica de meta de conversão ou receita.
* Testes que usam [[!DNL Analytics for Target] (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) como fonte de relatórios são avaliados em dados [!DNL Analytics].
* Testes que usam [[!DNL Customer Journey Analytics]](../c-integrating-target-with-mac/cja/target-reporting-in-cja.md) como fonte de relatórios são avaliados em dados [!DNL Customer Journey Analytics].

Uma experiência é comparada com o controle somente depois de receber pelo menos 1.000 visitantes.

### [!UICONTROL Decisão pronta]

![](assets/actionable-priorities-3.png)

Esse sinal indica que um teste tem uma experiência vencedora. Um desafiante é considerado o vencedor quando atende às seguintes condições:

* Ele supera o controle na métrica de meta em pelo menos 1%.
* Atinge uma confiança de pelo menos 95%. Esse limite aumenta com o número de experiências em comparação, por exemplo, a 97,5% para um teste com três experiências.
* A sua confiança manteve-se igual ou superior ao limiar dos dois últimos controlos semanais.
* O teste atingiu o tamanho de amostra de um teste planejado corretamente.

Desde que o teste continue a dividir o tráfego, os visitantes que se convertem melhor na experiência vencedora são direcionados para outras experiências. A ação recomendada é implantar a experiência vencedora em todo o seu tráfego para garantir a melhoria. Se, em vez disso, você terminar o teste, seus visitantes verão o conteúdo padrão, que pode ser diferente da experiência de controle.

Cada cartão exibe a confiança atingida pela experiência vencedora e a ação recomendada. O valor **[!UICONTROL Lift]** indica a melhora do desempenho da experiência vencedora em relação ao controle, como uma porcentagem do valor de controle.

Para preparar a implantação da experiência vencedora com o Colaborador, selecione **[!UICONTROL Planejar implantação com o Colaborador]** no cartão.

O sinal ainda não foi gerado nos seguintes casos:

* A confiança excede o limite, mas o teste não atingiu o tamanho de amostra planejado.
* A confiança excedeu o limite somente durante a semana atual e o teste tem dados para pelo menos duas semanas.
* A confiança voltou a cair abaixo do limite.

Nesses casos, o sinal é gerado durante uma execução diária posterior, uma vez que a condição é atendida.

### [!UICONTROL Em risco]

![](assets/actionable-priorities-4.png)

Este sinal indica que é improvável que um teste produza um resultado conclusivo com sua configuração atual. Um teste é considerado em risco nos seguintes casos:

* O controle tem menos de 1.000 visitantes.
* Nenhuma experiência atingiu a confiança de 80% e o controle ainda não tem conversões ou exigiria mais de 90 dias para atingir significância.

Somente testes com uma métrica de meta de conversão são avaliados para esse sinal.

As ações recomendadas são aumentar a alocação de tráfego do teste, remover experiências para que o tráfego se concentre em menos experiências se o teste tiver três ou mais, ou revisar o escopo do teste com seu proprietário. Quando o teste não receber visitantes, verifique se a localização, o público-alvo e o agendamento correspondem ao tráfego direto.

Cada cartão exibe o nome da atividade, o tempo decorrido desde que o sinal foi detectado, o motivo pelo qual o teste está em risco e a ação recomendada. Para analisar o teste com [Colaborador](/help/main/c-intro/coworker-skills.md), selecione **[!UICONTROL Diagnosticar com Colaborador]** no cartão.

### [!UICONTROL Tendência para o vencedor]

![](assets/actionable-priorities-5.png)

Esse sinal indica que um teste tem uma experiência de liderança promissora, mas seu resultado ainda não é conclusivo. Um teste está em tendência de vencedor quando atende às seguintes condições:

* A experiência de liderança tem um desempenho melhor que o controle em pelo menos 1%.
* Sua confiança é de pelo menos 80%, mas abaixo do limite necessário para identificar um vencedor. Esse limite é de 95% para um teste com duas experiências e aumenta de acordo com o número de experiências.
* A sua confiança manteve-se nos 5 pontos percentuais ao longo das últimas quatro semanas.
* O teste ainda não atingiu o número de visitantes necessário, mas pode atingi-lo em 90 dias.

A ação recomendada é considerar a alternância da atividade para [[!UICONTROL Alocação automática]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), que direciona mais tráfego para a experiência principal enquanto o teste é concluído. Esse switch aumenta as conversões durante o restante do teste, mas não produz um resultado mais rápido. Mantenha o teste A/B manual se o objetivo for classificar todas as experiências ou obter um resultado estatisticamente significativo.

Cada cartão exibe o nome da atividade, o tempo decorrido desde que o sinal foi detectado e a experiência principal, que ainda não é conclusiva. Você também pode verificar a **[!UICONTROL Confiança]** atual da experiência principal. Para revisar o teste com o Colaborador, selecione **[!UICONTROL Verificar com o Colaborador]** no cartão.

## [!UICONTROL Candidatos a Teste]

A guia **[!UICONTROL Candidatos a Teste]** identifica oportunidades para iniciar o teste ou a personalização de conteúdo. Os locais ocupados que nenhuma atividade usa e os recursos pagos que sua conta não usa representam o tráfego e o valor que seu programa de otimização ainda não captura. Essa guia lista essas oportunidades, para que você possa decidir onde criar sua próxima atividade.

A guia contém os seguintes sinais:

* [Candidato a teste](#test-candidate) para um local que recebe tráfego significativo, mas que nenhuma atividade usa.
* [Personalização não usada](#unused-personalization) para uma conta que tem direito a recursos de personalização, mas não os usa.

![](assets/actionable-priorities-6.png)

### [!UICONTROL Candidato a teste]

Esse sinal indica que um local recebe tráfego significativo, mas que nenhuma atividade o utiliza, portanto, esse tráfego nunca foi testado. Um local é listado quando atende às seguintes condições:

* Ele recebeu uma média de pelo menos 10.000 solicitações por dia nos últimos 90 dias.
* Ele ainda recebe tráfego, com pelo menos uma solicitação nos últimos 14 dias.
* Ela não é usada por nenhuma atividade, exceto atividades encerradas ou arquivadas.

A mbox global e as mboxes cujo nome contém termos como sinalizador, recurso, configuração, rastreamento ou parâmetro são excluídas, pois não são usadas para fornecer conteúdo.

A ação recomendada é criar um teste neste local. Um teste em um local que já recebe tráfego é a maneira mais econômica de saber qual conteúdo converte melhor.

Cada cartão exibe o nome do local, o tempo decorrido desde que o sinal foi detectado e o número de solicitações que o local recebeu nos últimos 90 dias. Você pode verificar a média de **[!UICONTROL Tráfego]** do local, em solicitações por dia. Para criar um teste com o Coworker, selecione **[!UICONTROL Criar teste com o Coworker]** no cartão.

### [!UICONTROL Personalização não utilizada]

Este sinal indica que sua conta tem direito a [!DNL Automated Personalization] e [!DNL Recommendations], mas não tem nenhum tipo de atividade além das excluídas. Atividades inativas, finalizadas e arquivadas são consideradas, portanto, uma única atividade [!DNL Recommendations] ou [!DNL Automated Personalization] que não foi excluída impede esse sinal. Sua conta recebe no máximo um sinal desse tipo.

A ação recomendada é criar uma atividade de qualquer tipo, para que os recursos incluídos em seu direito produzam resultados.

O cartão exibe o tempo decorrido desde que o sinal foi detectado e indica que sua conta não usa os recursos de personalização aos quais tem direito. Para explorar opções de personalização com o Co-worker, selecione **[!UICONTROL Explorar com o Co-worker]** no cartão.

## [!UICONTROL Limpeza]

A guia **[!UICONTROL Cleanup]** identifica os itens que você pode remover ou reutilizar. Esses itens não exigem ação imediata. O banner **[!UICONTROL O que vale a pena limpar]** na parte superior da guia resume os itens detectados, e o bloco abaixo do banner indica o número de públicos-alvo não utilizados.

![](assets/actionable-priorities-7.png)

Esta tabela de públicos-alvo não utilizados lista os públicos-alvo [!DNL Target] que atendem às seguintes condições:

* O público-alvo foi criado e modificado pela última vez há mais de 60 dias.
* Nenhuma atividade usa o público-alvo, diretamente ou dentro de um público-alvo combinado, além das atividades encerradas ou arquivadas.

Os públicos que não podem ser excluídos da interface [!DNL Target], como os públicos de [!DNL Adobe Experience Platform] ou [!DNL Audience Manager], são excluídos. A lista exibe os 20 públicos-alvo que permaneceram inalterados por mais tempo, portanto, podem existir públicos-alvo não utilizados adicionais.

Para cada público-alvo, a lista exibe as seguintes informações:

* **[!UICONTROL Data de criação]**
* **[!UICONTROL Última data de modificação]**
* **[!UICONTROL Dias desde a modificação]**: o número de dias desde a última alteração no público-alvo. Esse valor não indica quando uma atividade usou o público pela última vez.

A remoção de públicos-alvo não utilizados mantém sua biblioteca de públicos-alvo fácil de navegar. Como alternativa, você pode reutilizar um público-alvo em um novo teste. Select o nome de um público-alvo para abri-lo e, em seguida, reutilizar o [público-alvo](/help/main/c-target/c-audiences/audiences.md) em uma atividade ou excluí-lo. Analise cada público-alvo individualmente antes de excluí-lo e evite excluir públicos-alvo em massa. Para examinar a lista com o Colaborador, selecione **[!UICONTROL Analisar com o Colaborador]**.

## Lembre-se

* Os sinais são atualizados uma vez por dia. Cada corrida substitui os sinais do dia anterior.

* Os sinais se aplicam a toda a conta.

* Cada tipo de sinal exibe no máximo 20 itens. Quando mais sinais são detectados, os seguintes itens são retidos:

  * **[!UICONTROL Decisão pronta]**: os testes com o aumento mais alto.
  * **[!UICONTROL Tendência para o vencedor]** e **[!UICONTROL Em risco]**: os testes com o maior tráfego diário por experiência.
  * **[!UICONTROL Candidato a teste]**: os locais com o maior número de solicitações diárias.
  * **[!UICONTROL Públicos-alvo não utilizados]**: os públicos-alvo que permaneceram inalterados por mais tempo.

* Se seu acesso estiver restrito a espaços de trabalho específicos, somente os sinais desses espaços serão exibidos, além dos sinais de localização e conta.
