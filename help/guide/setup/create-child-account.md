---
title: Account padre e figlio
description: Crea un account figlio in Real-Time CDP Collaboration selezionando un elemento padre durante l’impostazione.
badgeBeta: label="Beta" type="Informative"
hide: true
source-git-commit: a4472f168be02d0206a0ccf650eb5f550d17dfaf
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 1%
---

# Account padre e figlio {#parent-and-child-accounts}

Connetti un nuovo account a un account esistente in Real-Time CDP Collaboration selezionando un account principale durante l’impostazione.

## Relazioni account {#account-relationship-concepts}

Quando si crea un account figlio, Collaboration lo collega automaticamente all&#39;account padre selezionato. Padre e figlio descrivono la relazione tra gli account, non i loro ruoli di inserzionisti o editori.

In una tipica configurazione di rete per media di vendita al dettaglio, la rete utilizza un account di pubblicazione come elemento padre. I brand usano gli account degli inserzionisti come bambini.

## Prerequisiti {#prerequisites}

Conferma che la tua organizzazione abbia accesso alla creazione di account figlio. Questa funzione è disponibile solo per le organizzazioni selezionate.

Assicurati di poter aprire il flusso di lavoro di configurazione dell’account in Collaboration. Per informazioni generali sull&#39;accesso, vedere la [panoramica sul controllo degli accessi](/help/guide/permissions/overview.md).

Identifica un account Collaboration esistente nella tua organizzazione da utilizzare come principale. Puoi selezionare qualsiasi tipo di collaboratore, fatte salve le [limitazioni note](#known-limitations).

## Creare un account figlio {#create-a-child-account}

Apri il flusso di lavoro di configurazione dell&#39;account [&#128279;](/help/guide/setup/onboard-account.md#set-up-account). In **[!UICONTROL Dettagli]**, immettere un **[!UICONTROL Nome account]** e selezionare **[!UICONTROL Ruolo]** e **[!UICONTROL Settore]**.

Quindi, seleziona l&#39;account identificato da **[!UICONTROL Account padre]**.

![Nel passaggio Dettagli dell&#39;impostazione dell&#39;account viene visualizzato un account esistente selezionato nel campo Account padre.](../../assets/setup/create-child-account/select-parent-account.png)

Non è necessario configurare le chiavi di corrispondenza. Il passaggio **[!UICONTROL Corrispondenza chiavi]** scompare dopo aver selezionato un elemento padre. Quando crei l’account figlio, quest’ultimo eredita le chiavi di corrispondenza e i casi d’uso dall’elemento padre.

Completa i dettagli dell&#39;account richiesti rimanenti, quindi seleziona **[!UICONTROL Completa]**. Una finestra di dialogo di conferma conferma conferma che l’account secondario è stato creato correttamente.

![Nella scheda Account personale vengono visualizzati il nuovo profilo dell&#39;account secondario e la notifica di creazione dell&#39;account completata.](../../assets/setup/create-child-account/child-account-created.png)

## Trovare la connessione padre {#find-the-account-connection}

Per trovare la connessione all&#39;elemento padre, passare innanzitutto all&#39;account figlio.

Apri **[!UICONTROL Connetti]** e seleziona **[!UICONTROL Le mie connessioni]**. Trovare il padre in base al nome account selezionato durante l&#39;impostazione.

![Nella scheda Connessioni dell&#39;account secondario è visualizzata la scheda dell&#39;account padre con lo stato Attivo e l&#39;azione Visualizza connessione.](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

Select **[!UICONTROL Visualizza connessione]** per aprire i dettagli della connessione. Per ulteriori informazioni, vedere [Visualizzare una connessione](/help/guide/connect/manage-connections.md#view-connection).

## Trova un account figlio {#view-and-filter-accounts}

Per trovare un account figlio per nome, passare innanzitutto al relativo account padre.

Apri **[!UICONTROL Connetti]** e seleziona **[!UICONTROL Le mie connessioni]**. In **[!UICONTROL Connessioni esistenti]**, trovare l&#39;account figlio.

![La sezione Connessioni esistenti nell&#39;account padre mostra la scheda dell&#39;account figlio con stato Attivo e l&#39;azione Visualizza connessione.](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

Select **[!UICONTROL Visualizza connessione]** per aprire i dettagli della connessione.

## Limitazioni note {#known-limitations}

I seguenti limiti si applicano quando si crea un account figlio o se ne gestisce la relazione:

* Non è possibile utilizzare un account figlio come padre di un altro account figlio.
* Ogni account figlio può avere un solo account padre.
* Non è possibile convertire un conto esistente in un conto figlio assegnandolo a un conto padre.
* Impossibile rimuovere la relazione padre da un account figlio.

## Passaggi successivi {#next-steps}

Dopo aver creato un account figlio, puoi concedere l’accesso ai tipi di pubblico dell’account principale tramite una connessione idonea. Se la sovvenzione consente la creazione di un pubblico, puoi anche utilizzare i tipi di pubblico condivisi per creare nuovi tipi di pubblico nell’account secondario. Se la tua organizzazione ha accesso all’attivazione diretta, puoi impostarla separatamente.

* [Concedere l’accesso ai tipi di pubblico dell’account principale](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [Trovare e utilizzare tipi di pubblico condivisi](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [Verifica prerequisiti per l’attivazione diretta](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [Configurare e gestire le destinazioni](/help/guide/destinations/manage-destinations.md)
