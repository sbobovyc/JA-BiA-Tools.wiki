Questa documentazione è stata scritta per guidare gli utenti finali che vogliono cominciare a sviluppare modifiche (MOD) per Jagged Alliance: Back in Action. In questa guida si fa riferimento alle versioni compilate degli sturmenti.

## Preparare gli strumenti:
1. Cliccare il link sottostante:  
[Strumenti (Tools)](http://github.com/sbobovyc/JA-BiA-Tools/tree/master/dist)  
2. Cliccare su ogni file 
3. Cliccare il tasto _Raw_ che si trova in alto a destra  
Nota: find_pkle.exe dev'essere scaricato da http://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxzYm9ib3Z5Y3xneDo3NDFjMDEwZTYzZjE3MmIy
4. Se non si ha familiarità con la riga di comando (CMD) di Windows, si consiglia di leggere [questa breve appendice.](http://github.com/sbobovyc/JA-BiA-Tools/wiki/Windows-command-line)

## Preparazione alternativa (se si vogliono scaricare tutti i sorgenti)  
1. Cliccare sul link sottostante:  
[Sorgenti in archivio .zip](http://github.com/sbobovyc/JA-BiA-Tools/zipball/master)  
2. Salvare l'archivio
3. Estrarre i files
4. Gli strumenti si trovano nella cartella _sbobovyc-JA-BiA-Tools-{version}\dist_

## Formati dei files
* pak - formato di archiviazione personalizzato utilizzato in JA: BIA
* pak.crypt - file in formato pak successivamente criptati
* ctx - testo compilato (Compiled TeXt), contengono i testi del gioco, supporta linguaggi multipli
* deg - contiene informazioni riguardo le "dynamic decal"
* cui - Compiled User Interface file, definisce la GUI ed il suo posizionamento (layout)
* crf - Compiled Resource File, modelli tridimensionali (3D) usati da JA:BIA
* caf - Compiled Animation File

## Descrizione Strumenti
* pak_magick.exe - spacchetta i files in formato .pak
* ctx_magick.exe - decompila/compila i files in formato .ctx
* deg_magick.exe - decompila/compila i files in formato .deg
* find_pkle.exe - recupera interface_win32.pak e configs_win32.pak dalla memoria del gioco

## Utilizzo gli Strumenti
Ogni strumento è accompagnato dalla documentazione interna.

1. Aprire il prompt dei comandi (esegui-> CMD)
2. Accedere alla cartella che contiene gli strumenti
3. Eseguire gli strumenti con l'argomento -h:
pak_magick.exe -h   
4. Verrà visualizzata la documentazione interna

## Drag and drop 
* con tutti gli strumenti di unpacking/packing si puo utilizzare il drag&drop  
* esempio: trascina data_win32.pak sull'icona di pak_magick.exe

## Primi Passi
1. Avviare il gioco
2. Torna al desktop (Alt+Tab) ed esegui _find_pkle.exe_ per ottenere _configs_win32.pak_ ed _interface_win32.pak_ decriptati
3. Uscire dal gioco
4. Copiare configs_win32.pak,interface_win32.pak e tutti i files .pak nella cartella principale di JABIA in una cartella nella quale elaborarli  
5. Estrarre configs_win32.pak e interface_win32.pak  
6. Estrarre sequenzialmente tutti i files data*_win32.pak a cominciare da data_win32.pak 
7. Estrarre sequenzialmente tutti i files voice*_win32.pak files a cominciare da voice_win32.pak
8. Dovrebbe essere presente la cartella bin_win32 all'interno della quale saranno presenti tutti i files di configurazione e gli assets del gioco tranne i livelli, i video ed alcuni suoni.