---
keywords: Script de perfil;atributos de script de perfil;atividades mutuamente exclusivas
description: Saiba como usar atributos de perfil para configurar testes no Adobe [!DNL Target] que comparam várias atividades, mas não permitem que os mesmos visitantes participem de cada atividade.
title: Posso usar scripts de perfil para testar atividades mutuamente exclusivas?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '750'
ht-degree: 23%
---
# Usar scripts de perfil para testar atividades mutuamente exclusivas {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como usar atributos de perfil no [!DNL Adobe Target] para configurar testes que comparam duas ou mais atividades sem permitir que os mesmos visitantes participem de cada atividade.

>[!ENDSHADEBOX]

Testar atividades mutuamente exclusivas evita que um visitante em uma atividade afete os resultados do teste de outras atividades. Quando um visitante participa de várias atividades, pode ser difícil determinar se o aumento positivo ou negativo resultou da experiência do visitante com uma atividade ou se as interações entre várias atividades afetaram os resultados de uma ou mais atividades.

Por exemplo, duas áreas de um sistema de comércio eletrônico podem ser testadas: tornando o botão &quot;Adicionar ao carrinho&quot; vermelho em vez de azul e um novo processo de finalização que reduz o número de etapas de cinco para dois. Se ambas as atividades tiverem o mesmo evento bem-sucedido (uma compra concluída), pode ser difícil determinar se o botão vermelho melhora as conversões ou se essas mesmas conversões também foram aumentadas devido ao processo de finalização aprimorado. Ao separar os testes em atividades mutuamente exclusivas, cada alteração pode ser testada independentemente.

## Antes de começar {#before-you-begin}

Lembre-se das seguintes informações ao usar esses scripts de perfil:

* O script de perfil deve ser executado antes da inicialização da atividade e deve permanecer inalterado durante a duração da atividade.
* Essa técnica reduz a quantidade de tráfego na atividade, o que pode exigir uma execução mais longa da atividade. Considere esse fato ao estimar a duração da atividade.

## Configurar duas atividades {#two-activities}

Configure duas atividades para que cada uma veja um grupo diferente de visitantes, para que nenhum visitante participe de ambas as atividades.

1. Para classificar visitantes em grupos que veem uma atividade diferente, crie um atributo de perfil. Um atributo de perfil pode classificar um visitante em um ou mais grupos. Para configurar um atributo de perfil chamado &quot;doisgrupos&quot;, crie o script a seguir:

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   As linhas a seguir do script determinam o grupo do visitante:

   | Linha | O que faz |
   | --- | --- |
   | `if (!user.get('twogroups'))` | Determina se o atributo de perfil *doisgrupos* está definido para o visitante atual. Se o atributo já estiver definido, nenhuma outra ação será necessária. |
   | `var ran_number=Math.floor(Math.random() *100)` | Declara uma nova variável chamada ran_number, define um valor decimal aleatório entre 0 e 1 e, em seguida, multiplica o valor por 100 e arredonda o resultado para baixo, criando um intervalo de 100 (0-100). Esse intervalo é útil para especificar uma porcentagem dos visitantes que visualizam a atividade. |
   | `if (ran_number <= 49)` | Inicia uma rotina que determina a qual grupo o visitante pertence. Se o resultado for entre 0-49, o visitante é atribuído ao GrupoA. Se o resultado for entre 50-100, o visitante é atribuído ao GrupoB. O grupo determina qual atividade o visitante visualizará. |

1. Depois de criar o atributo de perfil, configure a primeira atividade para segmentar a população desejada, exigindo que o parâmetro de perfil de usuário `user.twogroups` corresponda ao valor especificado para o GrupoA.

   >[!NOTE]
   >
   >Selecione uma mbox logo no início da página. Esse código determina se um visitante passa pela atividade. Desde que uma mbox seja encontrada primeiro pelo navegador, ela pode ser utilizada para definir esse valor.

1. Defina a segunda atividade para que o parâmetro de perfil do usuário `user.twogroups` corresponda ao valor especificado para o GrupoB.

## Configurar três ou mais atividades {#three-or-more}

Configurar três ou mais atividades mutuamente exclusivas é semelhante a configurar duas, mas o atributo de perfil JavaScript deve ser alterado para criar um grupo separado para cada atividade e determinar quem vê cada uma. A geração de números aleatórios é diferente, dependendo se um número ímpar ou par de grupos é criado.

Por exemplo, para criar quatro grupos, utilize o JavaScript a seguir:

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

Nesse exemplo, a matemática utilizada para gerar o número aleatório que atribui um visitante a um grupo é a mesma para somente dois grupos. Um número decimal aleatório é gerado e arredondado para baixo, criando um número inteiro.

### Usar um número ímpar de grupos {#odd-groups}

Se um número ímpar de grupos, ou qualquer número em que 100 não se divide uniformemente, for criado, não arredonde o decimal para baixo em um inteiro. Não arredondar os decimais possibilita especificar intervalos não inteiros. Para fazer isso, altere a seguinte linha:

| | Linha |
| --- | --- |
| Substituir | `var ran_number=Math.floor(Math.random()*100);` |
| Com | `var ran_number=Math.random()*100;` |

Por exemplo, para atribuir visitantes em três grupos iguais, utilize o código a seguir:

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
