Time Series Analysis (MD2SL)
================
Mirko Verardo
20 marzo 2025

# 1. Descrizione dei dati

La serie temporale utilizzata rappresenta il **valore medio giornaliero
di PM10 in diverse località della regione Friuli-Venezia Giulia da
gennaio 2005 a marzo 2025**. È stato scaricato dal seguente
[link](https://www.dati.friuliveneziagiulia.it/Ambiente/Aria-Particelle-Sospese-PM10/qp5k-6pvm/about_data)
del sito **dati.friuliveneziagiulia.it** (non serve la registrazione).

## Preparazione del dataset

Essendo il dataset costituito da più osservazioni giornaliere per
ciascuna località, è stata necessaria un’elaborazione preliminare del
dataset che le aggregasse in modo da adattarle ad una serie
stagionale.  
Si è scelto dunque di aggregare le osservazioni per **anno e stagione**
(in ordine: Inverno, Primavera, Estate, Autunno). Inoltre, si è scelto
di assegnare gli ultimi giorni di inverno di un anno (dal 21 al 31
dicembre) alle osservazioni dell’inverno dell’anno successivo (più
vicine temporalmente rispetto alle osservazioni del primo trimestre
dello stesso anno).  
Inoltre, per quanto riguarda la gestione degli **outlier**, sono state
tolte le osservazioni con dati insufficienti e con valori di PM10 molto
estremi.  
Inoltre, la serie è stata tagliata ad **autunno 2024** in modo che ogni
anno avesse lo stesso numero di stagioni (in pratica, è stato tolto
l’inverno del 2025).

    ##                   num
    ## 2005-0-Inverno   1161
    ## 2005-1-Primavera 1375
    ## 2005-2-Estate    1375
    ## 2005-3-Autunno   1300
    ## 2006-0-Inverno   1303
    ## 2006-1-Primavera 1358
    ## 2006-2-Estate    1366
    ## 2006-3-Autunno   1264
    ## 2007-0-Inverno   1412
    ## 2007-1-Primavera 1728
    ## 2007-2-Estate    1709
    ## 2007-3-Autunno   1659
    ## 2008-0-Inverno   1618
    ## 2008-1-Primavera 1668
    ## 2008-2-Estate    1506
    ## 2008-3-Autunno   1558
    ## 2009-0-Inverno   1653
    ## 2009-1-Primavera 1741
    ## 2009-2-Estate    1801
    ## 2009-3-Autunno   1662
    ## 2010-0-Inverno   1680
    ## 2010-1-Primavera 1677
    ## 2010-2-Estate    1806
    ## 2010-3-Autunno   1997
    ## 2011-0-Inverno   2081
    ## 2011-1-Primavera 2149
    ## 2011-2-Estate    2186
    ## 2011-3-Autunno   2029
    ## 2012-0-Inverno   2118
    ## 2012-1-Primavera 2308
    ## 2012-2-Estate    2377
    ## 2012-3-Autunno   2218
    ## 2013-0-Inverno   2133
    ## 2013-1-Primavera 2246
    ## 2013-2-Estate    2304
    ## 2013-3-Autunno   2105
    ## 2014-0-Inverno   2237
    ## 2014-1-Primavera 2450
    ## 2014-2-Estate    2351
    ## 2014-3-Autunno   2379
    ## 2015-0-Inverno   2349
    ## 2015-1-Primavera 2486
    ## 2015-2-Estate    2430
    ## 2015-3-Autunno   2302
    ## 2016-0-Inverno   2356
    ## 2016-1-Primavera 2568
    ## 2016-2-Estate    2509
    ## 2016-3-Autunno   2585
    ## 2017-0-Inverno   2414
    ## 2017-1-Primavera 2517
    ## 2017-2-Estate    2595
    ## 2017-3-Autunno   2450
    ## 2018-0-Inverno   2440
    ## 2018-1-Primavera 2520
    ## 2018-2-Estate    2542
    ## 2018-3-Autunno   2340
    ## 2019-0-Inverno   2357
    ## 2019-1-Primavera 2549
    ## 2019-2-Estate    2405
    ## 2019-3-Autunno   2394
    ## 2020-0-Inverno   2444
    ## 2020-1-Primavera 2605
    ## 2020-2-Estate    2345
    ## 2020-3-Autunno   2419
    ## 2021-0-Inverno   2404
    ## 2021-1-Primavera 2496
    ## 2021-2-Estate    2498
    ## 2021-3-Autunno    508
    ## 2022-0-Inverno    395
    ## 2022-1-Primavera  211
    ## 2022-2-Estate    1958
    ## 2022-3-Autunno   2482
    ## 2023-0-Inverno   2904
    ## 2023-1-Primavera 3137
    ## 2023-2-Estate    3046
    ## 2023-3-Autunno    301
    ## 2024-0-Inverno   2803
    ## 2024-1-Primavera 2906
    ## 2024-2-Estate    2996
    ## 2024-3-Autunno   3001

    ##                      mean
    ## 2005-0-Inverno   32.74604
    ## 2005-1-Primavera 19.25612
    ## 2005-2-Estate    16.84246
    ## 2005-3-Autunno   23.56275
    ## 2006-0-Inverno   28.66770
    ## 2006-1-Primavera 25.06036
    ## 2006-2-Estate    22.91043
    ## 2006-3-Autunno   31.46912
    ## 2007-0-Inverno   38.72650
    ## 2007-1-Primavera 26.87753
    ## 2007-2-Estate    19.91335
    ## 2007-3-Autunno   28.18928
    ## 2008-0-Inverno   42.79905
    ## 2008-1-Primavera 18.73184
    ## 2008-2-Estate    18.04464
    ## 2008-3-Autunno   27.11682
    ## 2009-0-Inverno   29.97808
    ## 2009-1-Primavera 20.98031
    ## 2009-2-Estate    16.69866
    ## 2009-3-Autunno   27.59368
    ## 2010-0-Inverno   32.61726
    ## 2010-1-Primavera 19.69226
    ## 2010-2-Estate    16.26593
    ## 2010-3-Autunno   21.16105
    ## 2011-0-Inverno   37.34485
    ## 2011-1-Primavera 20.76664
    ## 2011-2-Estate    17.33971
    ## 2011-3-Autunno   28.67225
    ## 2012-0-Inverno   35.93351
    ## 2012-1-Primavera 19.15473
    ## 2012-2-Estate    18.69163
    ## 2012-3-Autunno   23.44838
    ## 2013-0-Inverno   29.60690
    ## 2013-1-Primavera 17.77098
    ## 2013-2-Estate    16.58921
    ## 2013-3-Autunno   25.31076
    ## 2014-0-Inverno   28.92203
    ## 2014-1-Primavera 16.30819
    ## 2014-2-Estate    12.90439
    ## 2014-3-Autunno   21.96363
    ## 2015-0-Inverno   29.14743
    ## 2015-1-Primavera 18.67734
    ## 2015-2-Estate    19.03450
    ## 2015-3-Autunno   28.77456
    ## 2016-0-Inverno   32.90543
    ## 2016-1-Primavera 15.51840
    ## 2016-2-Estate    15.79142
    ## 2016-3-Autunno   22.07736
    ## 2017-0-Inverno   29.97605
    ## 2017-1-Primavera 16.35261
    ## 2017-2-Estate    14.47630
    ## 2017-3-Autunno   24.11660
    ## 2018-0-Inverno   24.55957
    ## 2018-1-Primavera 18.32470
    ## 2018-2-Estate    15.93225
    ## 2018-3-Autunno   20.12614
    ## 2019-0-Inverno   30.75508
    ## 2019-1-Primavera 16.67601
    ## 2019-2-Estate    15.69293
    ## 2019-3-Autunno   17.30531
    ## 2020-0-Inverno   28.52466
    ## 2020-1-Primavera 16.99541
    ## 2020-2-Estate    13.99034
    ## 2020-3-Autunno   19.61965
    ## 2021-0-Inverno   25.67644
    ## 2021-1-Primavera 13.31274
    ## 2021-2-Estate    16.02729
    ## 2021-3-Autunno   12.79908
    ## 2022-0-Inverno   29.51147
    ## 2022-1-Primavera 12.15109
    ## 2022-2-Estate    15.20692
    ## 2022-3-Autunno   18.78368
    ## 2023-0-Inverno   29.75342
    ## 2023-1-Primavera 13.46783
    ## 2023-2-Estate    15.35588
    ## 2023-3-Autunno   18.08306
    ## 2024-0-Inverno   27.73671
    ## 2024-1-Primavera 15.11253
    ## 2024-2-Estate    16.52870
    ## 2024-3-Autunno   19.32256

![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_1_bis-1.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_1_bis-2.png)<!-- -->

    ## 
    ##  Augmented Dickey-Fuller Test
    ## 
    ## data:  y
    ## Dickey-Fuller = -4.1095, Lag order = 4, p-value = 0.01
    ## alternative hypothesis: stationary

    ## 
    ##  KPSS Test for Level Stationarity
    ## 
    ## data:  y
    ## KPSS Level = 1.5732, Truncation lag parameter = 3, p-value = 0.01

Dal grafico, si può notare in maniera evidente il carattere stagionale
della serie (presenza di picchi nelle stagioni fredde). Inoltre, si può
anche notare come i valori medi di PM10 tendano a calare nel corso degli
anni (possibile presenza di un leggero trend lineare negativo).  
Inoltre, il grafico del correlogramma mostra un decadimento lento in
corrispondenza dei lag stagionali.  
Infine, sia il test **ADF** sia il test **KPSS** risultano significativi
e portano quindi a conclusioni contrastanti sulla presenza di radici
unitarie e, quindi, sulla stazionarietà.

# 2. Modellazione dei dati

## SARIMA

Per adattare un modello SARIMA alla serie in esame, applico il
**seasonal 1-order differencing** e rieseguo lo studio di stazionarietà.

![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_2_sarima_1-1.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_2_sarima_1-2.png)<!-- -->

    ## 
    ##  Augmented Dickey-Fuller Test
    ## 
    ## data:  dy
    ## Dickey-Fuller = -5.4007, Lag order = 4, p-value = 0.01
    ## alternative hypothesis: stationary

Dal grafico, si può notare come **la serie in esame differenziata
stagionalmente al primo ordine sia stazionaria intorno alla media**.
Anche il correlogramma mostra come quasi ogni lag (a differenza dei
primi stagionali) sia all’interno dell’intervallo di confidenza.  
Inoltre, anche entrambi i test sulla presenza di radici unitarie
confermano la stazionarietà, in particolare:

- il test **ADF** risulta significativo, per cui si rifuta l’ipotesi
  nulla e quindi si esclude la presenza di radici unitarie
- il test **KPSS** non risulta significativo, per cui non è possibile
  rifiutare l’ipotesi nulla e quindi non è possibile confermare la
  presenza di radici unitarie

Inoltre, data la stazionarietà della serie e l’assenza di lag
significativi al di fuori di quelli stagionali, non si ritiene
necessaria l’ulteriore applicazione delle differenze del primo ordine
non stagionali.  
Per tanto, vengono fissati $d = 0$ e $D = 1$.

![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_2_sarima_2-1.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_2_sarima_2-2.png)<!-- -->

Dal grafico dell’**ACF** si deducono gli ordini $q$ e $Q$ di **MA**
mentre dal grafico del **PACF** si deducono gli ordini $p$ e $P$ di
**AR**.  
Per stimare gli ordini $p$ e $q$ non stagionali, il procedimento è il
medesimo adottato per le serie non stagionali. Invece, per quanto
riguarda la stima di $P$e $Q$ stagionali, si guardano i valori
significativi in corrispondenza dei lag stagionali.  
In particolare, i lag non stagionali sono tutti dentro l’intervallo di
confidenza, quindi si stimano $q = 0$ e $p = 0$. Mentre, per quanto
riguarda i lag stagionali, si nota che l’ACF è fuori dalle bande fino al
lag 12 e che il PACF è fuori dalle bande fino al lag 8. Si stimano
quindi $Q = 3$ e $P = 2$.  
Per tanto, viene stimato manualmente un modello **SARIMA(0, 0, 0)(2, 1,
3)\[4\] con drift**.  
Inoltre, viene anche individuato un modello tramite selezione
automatica, che risulta essere un **SARIMA(0, 0, 3)(0, 1, 1)\[4\] con
drift**.  
In entrambi i modelli si ritiene utile e plausibile la presenza del
drift a fronte di un leggero trend lineare negativo.

    ## Series: y 
    ## ARIMA(0,0,0)(2,1,3)[4] with drift 
    ## 
    ## Coefficients:
    ##         sar1     sar2     sma1    sma2     sma3    drift
    ##       0.0946  -0.9080  -1.0342  0.9600  -0.6069  -0.1151
    ## s.e.  0.1213   0.0978   0.1840  0.2275   0.1896   0.0182
    ## 
    ## sigma^2 = 8.16:  log likelihood = -188.89
    ## AIC=391.77   AICc=393.42   BIC=408.09

    ## Series: y 
    ## ARIMA(0,0,3)(0,1,1)[4] with drift 
    ## 
    ## Coefficients:
    ##          ma1     ma2     ma3     sma1    drift
    ##       0.1177  0.2754  0.2424  -0.8118  -0.1024
    ## s.e.  0.1156  0.1139  0.1295   0.0955   0.0335
    ## 
    ## sigma^2 = 8.73:  log likelihood = -190.08
    ## AIC=392.17   AICc=393.38   BIC=406.15

    ## Series: y 
    ## Regression with ARIMA(0,0,3)(0,1,1)[4] errors 
    ## 
    ## Coefficients:
    ##          ma1     ma2     ma3     sma1     xreg
    ##       0.1177  0.2754  0.2424  -0.8118  -0.1024
    ## s.e.  0.1156  0.1139  0.1295   0.0955   0.0335
    ## 
    ## sigma^2 = 8.73:  log likelihood = -190.08
    ## AIC=392.17   AICc=393.38   BIC=406.15

Provando a fittare un modello stagionale di regressione lineare in base
al tempo, si può notare come si ottenga lo stesso modello individuato
tramite selezione automatica.

# 3. Definizione formale dei modelli

## SARIMA (stima manuale)

Il modello **SARIMA(0, 0, 0)(2, 1, 3)\[4\] con drift** è un modello
ARIMA puramente stagionale:

$$ \phi_2^{(S)} (L^4) \Delta_S Y_t = \omega + \psi_3^{(S)} (L^4) \varepsilon_t \\ Y_t = \omega + \phi_1^{(S)} Y_{t-4} + \phi_2^{(S)} Y_{t-8} + \varepsilon_t + \psi_1^{(S)} \varepsilon_{t-4} + \psi_2^{(S)} \varepsilon_{t-8} + \psi_3^{(S)} \varepsilon_{t-12} $$

con drift $\omega = -0.1151$ (trend lineare negativo),
$\phi_1^{(S)} = 0.0946$, $\phi_2^{(S)} = -0.9080$,
$\psi_1^{(S)} = -1.0342$, $\psi_2^{(S)} = 0.96$,
$\psi_3^{(S)} = -0.6069$ e $\varepsilon_t \sim \text{WN}(0, \sigma^2)$.

    ## Series: y 
    ## ARIMA(0,0,0)(2,1,3)[4] with drift 
    ## 
    ## Coefficients:
    ##         sar1     sar2     sma1    sma2     sma3    drift
    ##       0.0946  -0.9080  -1.0342  0.9600  -0.6069  -0.1151
    ## s.e.  0.1213   0.0978   0.1840  0.2275   0.1896   0.0182
    ## 
    ## sigma^2 = 8.16:  log likelihood = -188.89
    ## AIC=391.77   AICc=393.42   BIC=408.09

## SARIMA (stima automatica)

Il modello **SARIMA(0, 0, 3)(0, 1, 1)\[4\] con drift** è un modello
ARIMA che comprende sia una componente stagionale sia una non
stagionale:

$$ \Delta_S Y_t = \omega + \psi_3 (L) \psi_1^{(S)} (L^4) \varepsilon_t \\ Y_t = \omega + Y_{t-4} + \varepsilon_t + \psi_1 \varepsilon_{t-1} + \psi_2 \varepsilon_{t-2} + \psi_3 \varepsilon_{t-3} + \psi_1^{(S)} \varepsilon_{t-4} + \psi_1^{(S)} \psi_1 \varepsilon_{t-5} + \psi_1^{(S)} \psi_2 \varepsilon_{t-6} + \psi_1^{(S)} \psi_3 \varepsilon_{t-7} $$

con drift $\omega = -0.1024$ (trend lineare negativo),
$\psi_1 = 0.1177$, $\psi_2 = 0.2754$, $\psi_3 = 0.2424$,
$\psi_1^{(S)} = -0.8118$ e $\varepsilon_t \sim \text{WN}(0, \sigma^2)$.

    ## Series: y 
    ## ARIMA(0,0,3)(0,1,1)[4] with drift 
    ## 
    ## Coefficients:
    ##          ma1     ma2     ma3     sma1    drift
    ##       0.1177  0.2754  0.2424  -0.8118  -0.1024
    ## s.e.  0.1156  0.1139  0.1295   0.0955   0.0335
    ## 
    ## sigma^2 = 8.73:  log likelihood = -190.08
    ## AIC=392.17   AICc=393.38   BIC=406.15

# 4. Diagnostica dei modelli e stima degli errori di previsione

## SARIMA (stima manuale)

![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_manuale-1.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_manuale-2.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_manuale-3.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_manuale-4.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_manuale-5.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_manuale-6.png)<!-- -->

    ## 
    ##  Box-Pierce test
    ## 
    ## data:  r0
    ## X-squared = 8.8597, df = 11, p-value = 0.6348

Perchè il modello SARIMA prescelto sia effettivamente adatto alla serie,
i residui devono essere compatibili con il processo WN, in modo da
essere stime consistenti del processo {$\varepsilon_t$}. Per fare
questo, è necessario verificare le seguenti condizioni:

- **i residui non devono essere autocorrelati**, ovvero l’ACF dei
  residui deve essere dentro l’intervallo di confidenza (controllando
  eventualmente tramite Box-Pierce test fino ai lag più critici)
- **i residui devono avere varianza costante (omoschedasticità)**,
  ovvero i residui al quadrato non devono essere autocorrelati

Dai correlogrammi dei residui e dei residui al quadrato, entrambi con
tutti i lag all’interno dell’intervallo di confidenza, le due condizioni
di cui sopra risultano entrambe verificate. Un’ulteriore conferma è data
dal test di Box-Pierce non significativo eseguito fino al critico lag 11
per i residui, mentre l’ACF dei residui al quadrato è tutto dentro le
bande di confidenza.  
Inoltre, è necessario verificare che la varianza condizionata della
serie in esame sia costante e pari alla varianza del processo WN
(altrimenti significa che varia nel tempo). Per fare questo, oltre a
verificare l’omoschedasticità, si confrontano i residui/residui al
quadrato con i fitted values.  
Dai suddetti plot, si vede che non vi è alcuna relazione e che i residui
sono stazionari intorno allo zero e con ampiezza circa costante.

## SARIMA (stima automatica)

![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_auto-1.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_auto-2.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_auto-3.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_auto-4.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_auto-5.png)<!-- -->![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_4_auto-6.png)<!-- -->

    ## 
    ##  Box-Pierce test
    ## 
    ## data:  r1
    ## X-squared = 6.1057, df = 11, p-value = 0.8662

La stessa analisi grafica con test di Box-Pierce e le stesse
considerazioni valgono anche per il modello SARIMA stimato
automaticamente.

## Stima degli errori di previsione

Scelgo di stimare gli errori di previsione prendendo come riferimento il
modello SARIMA stimato automaticamente. Inoltre, è necessario scegliere
anche un orizzonte temporale. Più elevato è l’orizzonte e più dati
intermedi (compresi tra la previsione e quelli usati per la sua stima)
verranno scartati. Questo si traduce in un minor numero di previsioni
possibili e, di conseguenza, in un minor numero di errori di previsione
da aggregare per stimare la metrica.  
È stato quindi individuato il valore massimo che l’orizzonte può
assumere nella serie in esame ed è stato scelto come orizzonte un valore
intermedio (corrispondente a 10 anni) in modo da evitare che la metrica
oscillasse troppo a causa della presenza di pochi dati.

![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_5_1-1.png)<!-- -->

Le stime degli errori RMSE e MAE oscillano ma tendono a crescere
all’aumentare del tempo (risultato atteso).  
Inoltre, in base a RMSE, anche con orizzonti temporali ragionevolmente
lunghi, la differenza rispetto agli errori di previsione con orizzonti
temporali più corti non sembra così importante rispetto a media e
varianza della serie.  
L’entità degli errori comunque non rappresenta una differenza in
assoluto significativa per i livelli di PM10 (la media annuale deve
essere inferiore a 40 µg/m3).

    ## [1] "Diff. RMSE al lag h:"

    ##      h=4     h=20 
    ## 2.503267 2.698081

    ## [1] "Media della serie: 22.260106"

    ## [1] "Varianza della serie: 6.900895"

![](md2sl_pw_mirko_verardo_2_files/figure-gfm/parte_5_3-1.png)<!-- -->

Dal grafico finale, oltre ad essere evidente l’andamento stagionale
della serie in esame, si può vedere come la presenza del drift (che
definisce un trend lineare negativo) faccia divergere le previsioni
negativamente e, quindi, con un andamento decrescente. Il risultato è
quindi atteso in base al modello stimato ed alle considerazioni fatte
all’inizio.
