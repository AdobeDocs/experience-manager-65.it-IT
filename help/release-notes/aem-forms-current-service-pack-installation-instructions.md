---
title: Istruzioni di installazione delle patch AEM Forms per AEM Forms
description: Istruzioni di installazione del service pack di AEM Forms per l’ambiente OSGi e JEE
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
exl-id: ae4c7e9d-9af8-4288-a6f9-e3bcbe7d153d
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 7d781d6f338b6f06230cf712b84080b92f600875
workflow-type: tm+mt
source-wordcount: '2296'
ht-degree: 14%
---
# Istruzioni di installazione di AEM 6.5 Forms Service Pack {#aem-form-patch-installation-instructions}

## Informazioni sulla versione

| Prodotto | Forms Adobe Experience Manager 6.5 |
|---|---|
| Versione | 6.5.25.0 |
| Tipo | Versione del Service Pack |
| Data | 10 giugno 2026 |
| URL di download | [Ultime versioni di AEM Forms](https://experienceleague.adobe.com/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases.html?lang=it) |

>[!NOTE]
>
>Per un elenco completo dei problemi risolti, consulta le ultime [note sulla versione di AEM Service Pack](/help/release-notes/release-notes.md).

## Cosa è incluso in Experience Manager Forms 6.5

Il Service Pack di Adobe Experience Manager (AEM) Forms include funzioni nuove e aggiornate, quali miglioramenti a livello di prestazioni, stabilità e sicurezza. AEM Forms rilascia Service Pack a intervalli regolari per fornire le funzioni e i miglioramenti più recenti. A seconda dello stack di tecnologia, scegliere uno dei percorsi seguenti per scaricare e installare il service pack nell&#39;ambiente:

* [Scarica e installa Service Pack per AEM Forms su JEE](#download-and-install-for-jee-service-pack)
* [Scarica e installa Service Pack per AEM Forms su OSGi](#download-and-install-for-osgi-service-pack)

>[!NOTE]
>
> * Adobe rilascia un programma di installazione completo ogni sei Service Pack. AEM 6.5 Forms Service Pack 18 (6.5.18.0) è l&#39;ultimo programma di installazione completo di JEE. Il programma di installazione completo supporta nuove piattaforme, mentre il programma di installazione dei Service Pack standard include nuove funzionalità, correzioni di bug e miglioramenti generali. Per le nuove installazioni o per utilizzare il software più recente per AEM 6.5 Forms su JEE, Adobe consiglia di utilizzare il programma di installazione completo di AEM 6.5.18.0 Forms su JEE invece delle versioni precedenti. Dopo aver utilizzato il programma di installazione completo, installare il service pack più recente.
> * Le funzionalità di AEM Forms, come Forms adattivo, disponibili in [AEM 6.5 QuickStart](https://experienceleague.adobe.com/it/docs/experience-manager-65/content/implementing/deploying/deploying/deploy), sono destinate esclusivamente alla valutazione. Per l’utilizzo in produzione, è essenziale ottenere una licenza valida per AEM Forms.

<!--

## Prerequisites {#prerequisites}

From AEM Service Pack 6.5.19.0 and onwards, XMLFM (XML output) will be available in 64-bit only, therefore you require the latest [Microsoft Visual C++ Redistributable (2015-2022) 64-bit](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) to be installed on Windows Server prior to JEE or OSGi installation.

>[!NOTE]
> This prerequisite is required in addition to the already existing Microsoft Visual C++ Redistributable 32-bit.

-->

## Scaricare e installare Service Pack per AEM Forms su JEE {#download-and-install-for-jee-service-pack}

<!--
![JEE Installation](/help/forms/using/assets/jeeinstallation.png)
-->

+++&#x200B;1. Backup dell&#39;ambiente esistente

1. Eseguire il backup del repository [Adobe CRX, dello schema del database e di GDS (Global Document Storage)](https://experienceleague.adobe.com/it/docs/experience-manager-65/content/forms/administrator-help/aem-forms-backup-recovery/backing-aem-forms-data).
1. Esegui il backup della cartella &lt;*AEM_forms_root*>/deploy.

>[!NOTE]
>
> Prima di eseguire il programma di installazione di AEM Service Pack, verificare di disporre dei privilegi di accesso in scrittura per la directory di installazione di AEM.

+++

+++&#x200B;2. Scaricare il software richiesto

* [AEM Forms su JEE Service Pack](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases)

* [Servlet frammento](https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=%2Fcontent%2Fsoftware-distribution%2Fen%2Fdetails.html%2Fcontent%2Fdam%2Faem%2Fpublic%2Fadobe%2Fpackages%2Fcq650%2Ffeaturepack%2Forg.apache.felix.http.servlet-api-1.2.0_fragment_full.jar)

* [AEM Service Pack](/help/release-notes/release-notes.md)
* [Pacchetto di componenti aggiuntivi per Forms](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases)


+++

+++&#x200B;3. Installazione di pacchetti ridistribuibili di Microsoft Visual C++

* Scaricare e installare la versione a [64 bit dei pacchetti ridistribuibili di Microsoft Visual C++ per Visual Studio 2015, 2017, 2019 e 2022](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022) nel computer in cui è installato AEM 6.5 Forms.

>[!NOTE]
>
> Per garantire la disponibilità della versione più recente, installare Redistributable, anche se è installata una versione precedente.

+++

+++&#x200B;4. Installare AEM Forms su JEE Service Pack:

1. Arresta il server applicazioni.
1. Estrai l&#39;archivio del programma di installazione di **AEM Forms su JEE Service Pack** sul disco rigido:

   * **Windows**
     Passare alla directory appropriata sul supporto di installazione o sulla cartella del disco rigido in cui è stato copiato il programma di installazione, quindi fare doppio clic sul file `aemforms65_cfp_install.exe`.

     * (Windows a 32 bit) `Windows\Disk1\InstData\VM`
     * (Windows a 64 bit) `Windows_64Bit`\ `Disk1\InstData\VM`

   * **Linux®**
     Passare alla directory appropriata e da un tipo di shell `./aem65_cfp_install.bin`.

     * (Linux®) `Linux/Disk1/InstData/NoVM`

   Viene avviata una procedura di installazione guidata.

1. Nel pannello introduttivo, fai clic su **[!UICONTROL Avanti]**.
1. Nella schermata **Scegli cartella di installazione**, verifica che il percorso predefinito sia corretto per l&#39;installazione esistente oppure fai clic su **[!UICONTROL Sfoglia]** per selezionare la cartella alternativa in cui è installato AEM Forms, quindi fai clic su **[!UICONTROL Avanti]**.
1. Leggere le informazioni di riepilogo del Service Pack e fare clic su **[!UICONTROL Avanti]**.
1. Leggi le informazioni di riepilogo di pre-installazione e fai clic su **[!UICONTROL Installa]**.
1. Al termine dell’installazione, fai clic su **[!UICONTROL Avanti]** per applicare gli aggiornamenti della correzione rapida ai file installati.
1. **[Solo per Windows]:** Effettuare una delle seguenti operazioni:

   * Deselezionare l&#39;opzione **Avvia Configuration Manager** prima di fare clic su **[!UICONTROL Fine]**. Eseguire **Configuration Manager** utilizzando il file **ConfigurationManager.bat** in `[aem-forms root]\configurationManager\bin`.

   * In alternativa, deselezionare l&#39;opzione **Avvia Configuration Manager** prima di fare clic su **[!UICONTROL Fine]**. Prima di eseguire **Configuration Manager** utilizzando **ConfigurationManager.exe** o **ConfigurationManager_IPv6.exe**, passare alla directory *`<AEMForms_Install_Dir>\configurationManager\bin`* e sostituire **ConfigurationManager.lax** e **ConfigurationManager_IPV6.lax** con i file [ConfigurationManager.lax](/help/assets/ConfigurationManager.lax) e [ConfigurationManager_IPV6.lax](/help/assets/ConfigurationManager_IPv6.lax) più recenti, cercare e sostituire **axis-1.4.1.1.jar** con **asse-1.4.1.2.jar** in questi due file.

     >[!NOTE]
     >
     >* L&#39;aggiornamento o la sostituzione del file **ConfigurationManager.bat** consente di evitare l&#39;aggiornamento manuale dei file con estensione lax.

1. **[Solo per Unix]:** Il sistema seleziona la casella di controllo **Avvia Configuration Manager** per impostazione predefinita. Fai clic su **[!UICONTROL Fine]** per eseguire Configuration Manager immediatamente o su **Configuration Manager** in un secondo momento, deseleziona l&#39;opzione **Avvia Configuration Manager** prima di fare clic su **[!UICONTROL Fine]**. È possibile avviare **Configuration Manager** in un secondo momento utilizzando lo script appropriato nella directory `[AEM_forms_root]/configurationManager/bin`.

1. A seconda del server applicazioni in uso, scegliere uno dei seguenti documenti e seguire le istruzioni riportate nella sezione *Configurazione e distribuzione di AEM Forms*.

   * [Installazione e distribuzione di AEM Forms per JBoss®](https://helpx.adobe.com/content/dam/help/en/experience-manager/6-5/forms/pdf/install-single-server-jboss.pdf)
   * [Installazione e distribuzione di AEM Forms per WebSphere®](https://helpx.adobe.com/content/dam/help/en/experience-manager/6-5/forms/pdf/install-single-server-websphere.pdf)
   * [Installazione e distribuzione di AEM Forms per WebLogic](https://helpx.adobe.com/content/dam/help/en/experience-manager/6-5/forms/pdf/install-single-server-weblogic.pdf)
   * [Installazione e distribuzione di AEM Forms per il cluster JBoss®](https://helpx.adobe.com/content/dam/help/en/experience-manager/6-5/forms/pdf/install-cluster-jboss.pdf)
   * [Installazione e distribuzione di AEM Forms per il cluster WebSphere®](https://helpx.adobe.com/content/dam/help/en/experience-manager/6-5/forms/pdf/install-cluster-websphere.pdf)
   * [Installazione e distribuzione di AEM Forms per il cluster WebLogic](https://helpx.adobe.com/content/dam/help/en/experience-manager/6-5/forms/pdf/install-cluster-weblogic.pdf)


>[!NOTE]
>
>* Dopo aver installato il service pack di AEM Forms su JEE, è necessario rimuovere il pacchetto del componente aggiuntivo Forms dalla cartella `crx-repository\install` prima di riavviare l&#39;appserver. Scarica il pacchetto del componente aggiuntivo Forms più recente dal [portale di distribuzione software](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases).
>* Si consiglia di utilizzare il comando &#39;Ctrl + C&#39; per arrestare SDK. Il riavvio di AEM SDK utilizzando metodi alternativi, ad esempio l’arresto dei processi Java, genera incongruenze nell’ambiente di sviluppo AEM.
>* Per [Hotfix per Mitigare le vulnerabilità del framework di primavera per AEM Forms su JEE](/help/release-notes/aem-forms-hotfix.md), durante la distribuzione in un ambiente cluster, è essenziale assicurarsi che i localizzatori vengano avviati utilizzando JDK 17.

### Errore di convalida della topologia WebLogic {#weblogic-topology-validation}

In WebLogic con AEM Forms su JEE Service Pack 26 patch 136, il passaggio di Configuration Manager (LCM) `validateApplicationServerTopology` non riesce in entrambe le modalità GUI e CLI. Se si verifica questo problema, applicare la seguente soluzione alternativa manuale. (FORMS-30037)

1. Scarica [`forms-security-commons-1.0.6.jar`](https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/forms-security-commons-1.0.6.jar) da Software Distribution.
1. Posiziona il file JAR nella directory `configurationManager/lib` nella directory di installazione di AEM Forms. In Windows, ad esempio, il percorso è `C:\Adobe\Adobe_Experience_Manager_Forms\configurationManager\lib`; utilizzare la directory di installazione effettiva se è diversa.
1. Nella directory di Configuration Manager `bin`, modificare `ConfigurationManager.bat` (Windows) o `ConfigurationManager.sh` (Unix/Linux). Aggiungere il percorso completo di `forms-security-commons-1.0.6.jar` al percorso di classe esistente, mantenendo tutte le voci del percorso di classe esistenti.
1. Riavviare Configuration Manager in modalità GUI o CLI utilizzando il modulo di avvio modificato.
1. Eseguire nuovamente `validateApplicationServerTopology` e verificare che la convalida della topologia venga completata correttamente.

+++

+++&#x200B;5. Installa il frammento del servlet se non è installato (**Passaggio obbligatorio**)

<!--
   >[!NOTE]
   >
   > * If you are upgrading from **AEM Service Pack 6.5.15.0**, the installation of the **servlet fragment** is not required. For versions **AEM Service Pack 6.5.14.0** or earlier, it is **mandatory to install** the servlet fragment.
   -->

Per scaricare e installare il frammento del servlet:

1. Se non hai scaricato il frammento, scaricalo da [Distribuzione software](https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/featurepack/org.apache.felix.http.servlet-api-1.2.0_fragment_full.jar).

2. Avvia il server applicazioni, attendi che i registri si stabilizzino e verifichi lo stato del bundle.

3. Apri i bundle della console web. URL predefinito: `http://[Server]:[Port]/system/console/bundles`.

4. Fai clic su Installa/Aggiorna. Scegliere il frammento scaricato, `org.apache.felix.http.servlet-api-1.2.0_fragment_full.jar`. Fai clic su **Installa** o **Aggiorna**. Per stabilizzare il server applicazioni, attendere.

5. Arrestare il server applicazioni.

+++

+++&#x200B;6. Installare AEM Service Pack

1. Riavvia l’istanza prima dell’installazione se l’istanza è in modalità di aggiornamento (quando l’istanza è stata aggiornata da una versione precedente). Adobe consiglia di riavviare il sistema se il tempo di attività corrente di un’istanza è elevato.
1. Prima di eseguire l&#39;installazione, creare una copia istantanea o un nuovo backup dell&#39;istanza [!DNL Experience Manager].
1. Scarica il service pack da [Distribuzione software](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases). <!-- UPDATE FOR EACH NEW RELEASE -->
1. Apri Gestione pacchetti, quindi seleziona **[!UICONTROL Carica pacchetto]** per caricare il pacchetto. Per ulteriori informazioni, vedere [Gestione pacchetti](/help/sites-administering/package-manager.md).
1. Select il pacchetto, quindi selezionare **[!UICONTROL Installa]**.

**Installazione automatica**

Per installare automaticamente il service pack [!DNL ExperienceManager] è possibile utilizzare due metodi diversi.<!--       UPDATE FOR EACH NEW RELEASE -->

* Inserire il pacchetto nella cartella `../crx-quickstart/install` quando il server è disponibile online.
Il pacchetto viene installato automaticamente.

* Utilizza l&#39;API HTTP [da Gestione pacchetti](https://experienceleague.adobe.com/it/docs/experience-manager-65/content/sites/administering/contentmanagement/package-manager). Utilizzare `cmd=install&recursive=true` per installare i pacchetti nidificati.

  >[!NOTE]
  >
  >Experience Manager service pack non supporta l’installazione di Bootstrap. <!-- UPDATE FOR EACH NEW RELEASE -->

  **Convalida l&#39;installazione**

  Per informazioni sulle piattaforme certificate per l&#39;utilizzo di questa versione, vedere i [requisiti tecnici](/help/sites-deploying/technical-requirements.md).

  1. Nella pagina delle informazioni sul prodotto (`/system/console/productinfo`) viene visualizzata la stringa di versione aggiornata `Adobe Experience Manager (spversion)` in [!UICONTROL Prodotti installati].<!-- UPDATE FOR EACH NEW RELEASE -->
  1. Tutti i bundle OSGi sono **[!UICONTROL ACTIVE]** o **[!UICONTROL FRAGMENT]** nella console OSGi (usa la console Web: `/system/console/bundles`).
  1. La versione del bundle OSGi `org.apache.jackrabbit.oak-core` è 1.22.14 o successiva (utilizzare WebConsole: `/system/console/bundles`).

+++

+++&#x200B;7. Installare il pacchetto del componente aggiuntivo AEM Experience Manager Forms

1. Verificare di aver installato il service pack [!DNL Experience Manager].
1. Scarica il pacchetto corrispondente dei componenti aggiuntivi per Forms elencato in [Versioni di AEM Forms](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases) per il sistema operativo in uso.
1. Installare il pacchetto del componente aggiuntivo Forms come descritto in [Installazione dei pacchetti del componente aggiuntivo AEM Forms](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases).
1. Se si utilizzano lettere in Experience Manager 6.5 Forms, installare il [pacchetto di compatibilità AEMFD più recente](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases).

+++

## Scarica e installa Service Pack per AEM Forms su OSGi {#download-and-install-for-osgi-service-pack}


<!--
![OSGi Installation Steps](/help/forms/using/assets/osgiinstallation.png)
-->

+++&#x200B;1. Backup dell&#39;ambiente esistente

1. Esegui il backup del [repository Adobe CRX e dello schema di database](https://experienceleague.adobe.com/it/docs/experience-manager-65/content/forms/administrator-help/aem-forms-backup-recovery/backing-aem-forms-data).

>[!NOTE]
>
> Se si installa AEM Forms Service Pack per il database relazionale, è necessario eseguire il backup di DB_schema.

+++

+++&#x200B;2. Scaricare il software richiesto

* [AEM Service Pack](/help/release-notes/release-notes.md)
* [Pacchetto di componenti aggiuntivi per Forms](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases)

+++

+++ &#x200B;3. Installazione di pacchetti ridistribuibili di Microsoft Visual C++

* Scaricare e installare la versione a [64 bit dei pacchetti ridistribuibili di Microsoft Visual C++ per Visual Studio 2015, 2017, 2019 e 2022](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022) nel computer in cui è installato AEM 6.5 Forms.

>[!NOTE]
>
>
> Per garantire la disponibilità della versione più recente, installare Redistributable, anche se è installata una versione precedente.

+++

+++&#x200B;4. Installare AEM Service Pack

1. Riavvia l’istanza prima dell’installazione se l’istanza è in modalità di aggiornamento (quando l’istanza è stata aggiornata da una versione precedente). Adobe consiglia di riavviare il sistema se il tempo di attività corrente di un’istanza è elevato.
1. Prima di eseguire l&#39;installazione, creare una copia istantanea o un nuovo backup dell&#39;istanza [!DNL Experience Manager].
1. Scarica il service pack da [Distribuzione software](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases). <!-- UPDATE FOR EACH NEW RELEASE -->
1. Apri Gestione pacchetti, quindi seleziona **[!UICONTROL Carica pacchetto]** per caricare il pacchetto. Per ulteriori informazioni, vedere [Gestione pacchetti](https://experienceleague.adobe.com/it/docs/experience-manager-65/content/sites/administering/contentmanagement/package-manager).
1. Select il pacchetto, quindi selezionare **[!UICONTROL Installa]**.

**Installazione automatica**

Per installare automaticamente il service pack [!DNL Experience Manager] è possibile utilizzare due metodi diversi.<!--  UPDATE FOR EACH NEW RELEASE -->

* Inserire il pacchetto nella cartella `../crx-quickstart/install` quando il server è disponibile online. Il pacchetto viene installato automaticamente.
* Utilizza l&#39;API HTTP [da Gestione pacchetti](https://experienceleague.adobe.com/it/docs/experience-manager-65/content/sites/administering/contentmanagement/package-manager). Utilizzare `cmd=install&recursive=true` per installare i pacchetti nidificati.

  >[!NOTE]
  >
  >Experience Manager service pack non supporta l’installazione di Bootstrap. <!-- UPDATE FOR EACH NEW RELEASE -->

  **Convalida l&#39;installazione**

  Per informazioni sulle piattaforme certificate per l&#39;utilizzo di questa versione, vedere i [requisiti tecnici](/help/sites-deploying/technical-requirements.md).

  1. Nella pagina delle informazioni sul prodotto (`/system/console/productinfo`) viene visualizzata la stringa di versione aggiornata `Adobe Experience Manager (spversion)` in [!UICONTROL Prodotti installati]. <!-- UPDATE FOR EACH NEW RELEASE -->

  1. Tutti i bundle OSGi sono **[!UICONTROL ACTIVE]** o **[!UICONTROL FRAGMENT]** nella console OSGi (usa la console Web: `/system/console/bundles`).

     1. La versione del bundle OSGi `org.apache.jackrabbit.oak-core` è 1.22.14 o successiva (utilizzare la console Web: `/system/console/bundles`).

+++

+++&#x200B;5. Installare il pacchetto del componente aggiuntivo Adobe Experience Manager Forms (AEM)

1. Verificare di aver installato il service pack [!DNL Experience Manager].
1. Scarica il pacchetto corrispondente dei componenti aggiuntivi per Forms elencato in [Versioni di AEM Forms](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases) per il sistema operativo in uso.
1. Installare il pacchetto del componente aggiuntivo Forms come descritto in [Installazione dei pacchetti del componente aggiuntivo AEM Forms](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases).
1. Se si utilizzano lettere in Experience Manager 6.5 Forms, installare il [pacchetto di compatibilità AEMFD più recente](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/forms-updates/aem-forms-releases).

+++

## Risoluzione di problemi

* Se durante l&#39;installazione del service pack si chiude la **finestra di dialogo sull&#39;interfaccia utente di Gestione pacchetti**, per accedere alla distribuzione attendere la stabilizzazione dei log degli errori. Attendi i registri specifici relativi alla disinstallazione del bundle di aggiornamento prima di confermare che le installazioni sono state completate correttamente. In genere, questo problema si verifica nel browser Safari ma può verificarsi in modo intermittente su qualsiasi browser.

* Una volta completata l’installazione, controlla i registri di monitoraggio (error.log) per qualsiasi attività. Attendi alcuni minuti fino a quando non ci sarà alcuna attività nei registri. Riavvia l’istanza di AEM.

* Nel caso in cui si verifichi un **errore di indisponibilità del servizio** dopo l&#39;installazione del service pack di AEM Forms 6.5.15.0 o versione successiva, [installare il frammento servlet e il bundle](/help/forms/using/aem-service-pack-installation-solution.md) per correggere l&#39;errore.
