---
title: Configurare l'accesso ai ruoli in base all'account
description: Scopri come creare un ruolo per un account specifico in Adobe Real-Time CDP Collaboration. Assegna gli utenti al ruolo in modo che ogni team possa accedere all’account corretto.
hide: true
source-git-commit: c618aa226a03333f2480b3c403069b2e3c4b5c64
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 2%
---

# Configurare l&#39;accesso ai ruoli basati sull&#39;account

Utilizzare l’accesso ai ruoli basato sull’account in Adobe Real-Time CDP Collaboration per limitare gli utenti a account specifici. Crea un ruolo personalizzato, associalo a uno o più account Collaboration e assegna gli utenti al ruolo.

## Prima di iniziare

È necessario il ruolo **[!UICONTROL Collaboration Manager]** per creare account e gestire le autorizzazioni. Il ruolo consente l’accesso a tutti gli account Collaboration esistenti e futuri dell’organizzazione. Tale accesso include dati, tipi di pubblico, connessioni e flussi di lavoro associati a tali account.

## Creare un ruolo specifico per l’account

Crea un account Collaboration separato quando un team o un marchio deve gestire il proprio lavoro separatamente. Quindi crea un ruolo per l’account.

1. Crea un account Collaboration per il team.
1. Apri l&#39;area di lavoro **[!UICONTROL Autorizzazioni]**.
1. Select **[!UICONTROL Crea ruolo]**.
1. Inserisci il nome di un ruolo.
1. Select **[!UICONTROL Collaboration]** dal menu a discesa del prodotto.
1. Select l’account Collaboration a cui gli utenti devono accedere.
1. Assegna al team le autorizzazioni per le risorse Collaboration necessarie.
1. Salva il ruolo.

## Assegna utenti al ruolo

Aggiungi le persone che devono accedere all’account.

1. Apri il nuovo ruolo.
1. Select **[!UICONTROL Aggiungi utenti]**.
1. Cerca e seleziona gli utenti che desideri aggiungere.
1. Seleziona **[!UICONTROL Salva]**.

Il ruolo personalizzato consente l&#39;accesso solo agli account Collaboration associati a tale ruolo.

## Esempio: limitare l’accesso tramite il team

Una lega sportiva gestisce tre squadre in un&#39;unica organizzazione Collaboration. Crea un account separato e un ruolo personalizzato per ogni team:

| Account Collaboration | Ruolo personalizzato |
| --- | --- |
| Team 1 | Utenti team 1 |
| Team 2 | Utenti team 2 |
| Team 3 | Utenti team 3 |

Assegna gli utenti al ruolo per il loro team. Ad esempio, il ruolo Utenti team 1 consente l&#39;accesso all&#39;account Team 1, non al Team 2 o al Team 3.
