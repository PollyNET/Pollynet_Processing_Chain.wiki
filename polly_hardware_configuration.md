<!-- This page contains information about PollyXT

===POLLY NAMES (IDS)===

PollyXT_IfT: old PollyXT not available anymore

PollyXT_FMI: Finland by FMI (upgradted 2017)

PollyXT_CGE: Portugal (Fastcomtec daq)

PollyXT_UW: Warschau (now with 4 near-range channels)

PollyXT_TROPOS_SEA: Arielle (12 cahnnels)

Polly_1st: altes 2 Kanal Polly (not available anymore)

PollyXT_NIER: Korea (1 wavelength, 3 chanels)

PollyXT_LACROS (12 channels)

PollyXT_DWD (8 channels)

PollyXT_CV: Kap Verde

PollyXT_TROPOS: PollyXT_IfT after update Jan/Feb 2015 (12 channels)

PollyXT_TJK: Tajukistan

PollyXT_TAU: Israel, Tel aviv

PollyXT_CYP: Cyprus Polly at Limassol

===First range bin===

====Arielle (before Aug 2015)====

1. CNT80: 247

2. CNT80: 248


====New_Arielle (from August 2015):====

1. CNT80: 251

2. CNT80: 251

====MARTHA:====


1. CNT80: 248

2. CNT80: 249


====NOA:====

1. CNT80: 251 2 m

2. CNT80: 251 2 m

====UWA:====

1. CNT80: 251

2. CNT80: 251

====TROPOS:====

1. CNT80: 251
2. CNT80: 251


===Channel configuration ===
====PollyXT_Ift: Stand seit Sep/2011?====

0: 355

1: 532s

2: 387

3: 532

4: 607

5: 1064

6: 407

7: leer

====PollyXT_arielle:====

0: 355

1: 355s

2: 387

3: 407

4: 532

5: 532s

6: 607

7: 1064

8: 532 NF

9: 607 NF

10: 355 NF

11: 387 NF

====PollyXT_TROPOS:====

0: 355

1: 355s

2: 387

3: 407

4: 532

5: 532s

6: 607

7: 1064

8: 532 NF

9: 607 NF

10: 355 NF

11: 387 NF

====PollyXT_LACROS:====

0: 355

1: 355s

2: 387

3: 407

4: 532

5: 532s

6: 607

7: 1064

8: 532 NF

9: 607 NF

10: 355 NF

11: 387 NF

====PollyXT_FMI (new version since summer 2017):====

0: 355

1: 355s

2: 387

3: 407

4: 532

5: 532s

6: 607

7: 1064

8: 532 NF

9: 607 NF

10: 355 NF

11: 387 NF

====PollyXT_UW====

0: 355

1: 355s

2: 387

3: 407

4: 532

5: 532s

6: 607

7: 1064

8: 532 NF

9: 607 NF

10: 355 NF

11: 387 NF

====PollyXT_NOA (new version since ??):====

0: 355

1: 355s

2: 387

3: 407

4: 532

5: 532s

6: 607

7: 1064

8: 532 NF

9: 607 NF

10: 355 NF

11: 387 NF


====Polly1v2:====

0: 532

1: 532s

2: 532p

3: 532RR

4: 607

====Polly_NIER:====

0: 532

1: 532s

2: 607

====PollyXT_DWD:====

0: 355

1: 387

2: 532

3: 532s

4: 607

5: 1064

6: 532 NF

7: 607 NF




====PollyXT_CGE====
0-355, D355: 0.965

1-387, D387: 1,100

2-532, D532 3,9

3-532s, D532s 395

4-607, D607 1,1

5-1064



===Transmission ratios for depol calc===

====Convert to Volkers formulas:====

t=transmitted=total,
r=reflected=cross,
Dg=Transmissionsverhältnis gesamt,
Ds=Transmissionsverhältnis cross,
dann:

Gr=1, Gt=1

Ht=(1-Dg)/(1+Dg)

HR=(1-Ds)/(1+Ds)

K=1

Volumendepol dann:

dvol=(d*(GT+HT)-(GR+HR))/((GR-HR)-d*(GT-HT)), 
mit d=K/V * Psen/Ptot, mit Kalibration V=sqrt(Psen/Ptot(+45)*Psen/Ptot(-45))

ACHTUNG: Konversation
V=Vstar /((1+Dg)/(1+Ds))


Bsp: 

Arielle: Dg=1.09, Ds=500

Gr=1, Gt=1

Ht=-0.043

HR=-0.9960


Moritz:

"Man beachte die Vorzeichen. HR für cross ist immer negativ, fast -1, HT für total ist um die 0 und mal positiv und mal negativ.

GR = GT = K = 1.0  (bis jetzt)"

====PollyXT_IfT====

PollyXT_IfT, depol mit v* seit Sep. 2011.
Depol bei 532 nm seit nach Punta Arenas?

V* am '''5.11.2011''' in PRD 1.37/'''7.05E-2''' bei 231 für grün gesamt

V* am '''23.11.2011''' in PRD 1.37/'''8.06E-2''' bei 231 für grün gesamt

V* am '''BIS 20.08.2012 8 UTC''' in LE 1.37/'''8.79E-2''' bei 231 für grün gesamt

V* am '''AB 20.08.2012 8 UTC''' in LE 1.37/'''8.70E-2''' bei 231 für grün gesamt


V* '''22.4.2013''', Krauthausen 1.37/'''1.83E-1+-1.52E-2''' bei 231 fuer gruen gesamt

V* '''19.6.2013''' 1.37/'''1.26E-1''' bei 231 fuer gruen gesamt

V* '''17.7.2013''' 1.37/'''1.73E-1''' bei 231 fuer gruen gesamt

V* '''BIS 03.04.2014 8.30 UTC''' in LE 1.37/'''1.48E-1''' bei 231 für grün gesamt

V* '''AB 03.04.2014 18.33 UTC''' in LE 1.37/'''3.07E-2''' bei 231 für grün gesamt

V* am '''17.09.2014''' in Leipzig 1.37/'''0.108''' bei 231 für grün gesamt

V* am '''17.10.2014''' in Leipzig 1.37/'''1.05E-1''' bei 231 für grün gesamt

V* am '''7.11.2014''' in Leipzig 1.37/'''1.09E-1''' bei 231 für grün gesamt



Gemessen 06.03.2013 (gültig also rückwärts bis ?? (mind. August 2012)

D355	0.87803434

D532s	231.2982456

D387	1.071089341

D532	1.373144177

D607	1.048356219

D1064	1.070460705

D407	1.092511462



====PollyXT_UWA====

V* 18.06.2013 0.7/1.27E-1 1.02/3.64E-2 mit 500 fuer gesamte Kanaele

Gemessen 06.03.2013

D355	0.8

D355s   0.7 (ohne Depolfilter)

D387	1.11

D532 	1.02

D532s   140

D607	0.94

D1064	0.94

====PollyXT_arielle:====


until M96 (Meteorfahrt April 2013):

355: 0.71 oder 1.54 ??

532: 1.32 oder 1.07

1064: 1.08 +-0.02


Ronny since 11 September (ab Metoerfahrt):

355: 0.69+-0.02

532: 1.09 +-0.03

1064: 1.08 +-0.02

355s und 532s sind etwas winkelverschoben, aber laut Plot selbst dann immer noch >500. Ronny 11September


'''355'''

HT = +0.18343

HR = -0.996008

'''532'''

HT = -0.04306

HR = -0.996008


----------------------------------------------------------------------
Hope-Mel

V* am '''27.9.2013''' in Melpitz 1.09/'''9.44E-2+-1.1e-2''' bei 500 für grün gesamt

V* am '''27.9.2013''' in Melpitz 0.69/'''5.23E-2+-5.89E-3''' bei 500 für UV gesamt
------------------------------------------------------------------------

====PollyXT_DWD====

V* am '''24.4.2015''' in Leipzig 1.09/'''2.55E-2''' bei 500 für grün gesamt



====PollyXT_FMI (old)====

D355	1.25

D532s	500

D532	1.02

D1064	0.8

V* (4.4.2014 Hyytiala): 7.12E-2

V* (31.5.2015 Kuopio)until 2. July 2015: 6.77E-2+-8.94E-3

V* (10.8.2015 Kuopio)valid since 3. July 2015  until 12.08.2015: 3.35E-2 +-4.95E-3

V* (16.8.2015 Kuopio) valid since 13.08.2015 : 3.73E-2 +-4.50E-3


====PollyXT_FMI (new)====

gemessen am 20. Juni 2017

D355	1.25+-0.015

D355s	178.8+-5.5

D532	0.9+-0.02

D532s	1751.4+-197

'''355'''

HT = -0.1111

HR = -0.9888765

'''532'''

HT = +0.05263

HR = -0.998858

====PollyXT_TROPOS==== 
gemessen am 27.02.2015

D355 : 0.8986 +- 0.07865

D355s: 1086 +- 996.6

D387 : 1.006 +- 0.01353

D407 : 1.004  +- 0.01927

D532 : 1.435 +- 0.008668

D532s: 778.8 +- 17.19

D607 : 1.017 +- 0.01209

D1064: 1.026 +- 0.01185


'''355:'''

GT = 1.0

GR = 1.0

HT = 0.0534

HR = -0.99816

K    = 1.0


'''532:'''

GT = 1.0

GR = 1.0

HT = - 0.1786

HR = - 0.9974

K   = 1.0

====PollyXT_NOA====
gemessen am ???

D355 : 1

D355s: 500

D387 : ?

D407 :?

D532 : 0.89

D532s:500

D607 : ?

D1064: ?

Mit TROPOS BEAMEXPANDER:

V* am '''24.8.2016''' in Leipzig 0.89/'''5.48E-2''' bei 500 für grün gesamt

V* am '''24.8.2016''' in Leipzig 1/'''5.18E-2''' bei 500 für UV gesamt

mit NOA-BEAMEXPANDER

V* am '''24.8.2016''' in Leipzig 0.89/'''5.59E-2''' bei 500 für grün gesamt

V* am '''24.8.2016''' in Leipzig 1/'''5.12E-2''' bei 500 für UV gesamt

V* am '''31.12.2016''' in Leipzig 0.89/'''5.65E-2''' bei 500 für grün gesamt

V* am '''31.12.2016''' in Leipzig 1/'''3.67E-2''' bei 500 für UV gesamt

====Polly1v2====

Gemessen am 23.06.2016 (max/min 4 Mal).

D532tot: 1/1.085014298 (STD: 0.016695573, SEM: 0.008347786)

D532cr: 2015.734941 (STD: 104.0046009, SEM: 52.00230044)

D532co: 1/2047.405487 (STD: 271.2037407, SEM: 135.6018704)

D532rr: 2.01762653 (STD: 0.02712269, SEM: 0.013561345)

D607: 1/1.565625487 (STD: 0.010556248, SEM: 0.005278124)


HT = +0.040774 

HR = -0.999008

HT = +0.999024 (parallel)

====PollyXT_LACROS====

R355t = 0.97+/-0.01    R355c > 400 

R532t = 1.02+/-0.01    R532c > 400

'''355 nm'''

HT = 0.01523

HR = - 0.995

'''532 nm'''

HT = -0.00990

HR = -0.995

====PollyXT_TJK====

R355t = 1.052        R355c = 500

R532t = 1.005        R532c = 1666.6


'''355'''

HT = -0.02534

HR = -0.996008

'''532'''

HT = -0.002494

HR = -0.99880

====PollyXT_TAU====

R355t = 1.000        R355c = 450

R532t = 1.035        R532c = 1500

TAU

'''355 nm'''

HT = 0.00

HR = -0.99557

'''532 nm'''

HT = -0.01720

HR = -0.99867

===channel dead times===

# 'deadtime_polynomial' and 'deadtime_polynomial_error' are keywords. They need to match the string definitions in the script.
# Columns == Number of Channels; Number of Rows/Lines == Number of Polynomial Coefficients


====Arielle:====


deadtime_polynomial

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! 355 !!355s!! 387 !! 407 !!532 !!532s !!607 !!1064!!532nf !!607 nf!!355 nf!!387 nf
|-
|0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00
|-
|1.05116999e+00|| 9.60888028e-01|| 1.05200005e+00|| 1.06519997e+00|| 1.01435006e+00|| 9.73118007e-01|| 9.93000984e-01|| 1.00000000e+00|| 1.05224001e+00|| 1.05984998e+00
|-
| -2.58763996e-03|| 1.49820000e-03|| -1.69845996e-03|| -2.19709007e-03|| -9.15204990e-04|| 1.33066997e-03|| 8.23309005e-04|| 0.00000000e+00|| -2.18801992e-03|| -2.58366996e-03
|-
|2.61737994e-04|| 1.14460003e-04|| 1.73270004e-04|| 2.16910994e-04|| 2.04476994e-04|| 1.04633000e-04|| 1.07416003e-04|| 0.00000000e+00|| 2.38244000e-04|| 2.27943994e-04
|-
| -3.88458011e-06|| -1.99146007e-06|| -2.19540993e-06|| -2.93446010e-06||  -3.20551999e-06|| -1.68890006e-06|| -1.58588000e-06|| 0.00000000e+00|| -3.46476008e-06|| -3.04246009e-06
|-
|2.19759997e-08|| 1.37359999e-08|| 1.17476997e-08|| 1.61500999e-08|| 1.94241991e-08|| 1.15396999e-08|| 1.03728004e-08|| 0.00000000e+00|| 2.10122995e-08|| 1.66667995e-08
|}

deadtime_polynomial_error

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! 355 !!355s!! 387 !! 407 !!532 !!532s !!607 !!1064!!532nf !!607 nf
|-
|0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00
|-
|4.90682991e-03|| 6.26609987e-03|| 8.20550974e-03|| 8.35239980e-03|| 6.17886009e-03|| 5.57168014e-03|| 5.76419011e-03|| 0.00000000e+00|| 7.58804986e-03|| 9.43452958e-03
|-
|6.59742975e-04|| 8.50669981e-04|| 1.13190000e-03|| 1.14178995e-03|| 8.37341999e-04|| 7.60947005e-04|| 7.88971025e-04|| 0.00000000e+00|| 1.14349998e-03|| 1.28129998e-03
|-
|2.42574006e-05|| 3.15701982e-05|| 4.26580991e-05|| 4.26754996e-05|| 3.10280011e-05|| 2.83877998e-05|| 2.95008995e-05|| 0.00000000e+00|| 4.70826017e-05|| 4.77235990e-05
|-
|3.22130006e-07|| 4.24527997e-07|| 5.81871973e-07|| 5.77441028e-07|| 4.16569009e-07|| 3.83361993e-07|| 3.99421992e-07|| 0.00000000e+00|| 7.01737008e-07|| 6.44984993e-07
|-
|1.40274004e-09|| 1.87463001e-09|| 2.60348010e-09|| 2.56416999e-09|| 1.83652005e-09|| 1.69914005e-09|| 1.77482995e-09|| 0.00000000e+00|| 3.43190010e-09|| 2.86345991e-09 
|}

====TROPOS:====


deadtime_polynomial

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! 355 !!355s!! 387 !! 407 !!532 !!532s !!607 !!1064
|-
|0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00
|-
|0.992945|| 1.01167|| 0.972992|| 0.967406|| 1.00353|| 0.939087|| 0.984288|| 1.00000000e+00
|-
|1.07899e-005|| -0.00136013|| 0.00353332|| 0.00225764|| 0.000319747|| 0.00630481|| 0.00224030|| 0.00000000e+00
|-
|0.000130171|| 0.000167442|| -7.90981e-006|| 6.49490e-006|| 9.74017e-005|| -9.22412e-005|| 6.08159e-005|| 0.00000000e+00
|-
|-1.76472e-006|| -2.16730e-006|| 1.06451e-007|| 1.10354e-007|| -1.27750e-006|| 1.13992e-006|| -9.34388e-007|| 0.00000000e+00
|-
|1.06512e-008|| 1.16140e-008|| 1.42895e-009|| 2.07470e-011|| 7.60333e-009|| -2.17296e-009|| 7.60731e-009|| 0.00000000e+00
|}

deadtime_polynomial_error

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! 355 !!355s!! 387 !! 407 !!532 !!532s !!607 !!1064
|-
|0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00
|-
|0.00742159|| 0.00927673|| 0.00786514|| 0.00756405|| 0.00695673|| 0.00686053|| 0.00719892|| 0.00000000e+00
|-
|0.00109808|| 0.00137375|| 0.00119296|| 0.00114652|| 0.00106045|| 0.00102511|| 0.00108959|| 0.00000000e+00
|-
|4.48761e-005|| 5.62633e-005|| 4.95796e-005|| 4.77363e-005|| 4.42752e-005|| 4.21482e-005|| 4.51046e-005|| 0.00000000e+00
|-
|6.69513e-007|| 8.41153e-007|| 7.47570e-007|| 7.22076e-007|| 6.70495e-007|| 6.31030e-007|| 6.76389e-007|| 0.00000000e+00
|-
|3.28812e-009|| 4.13844e-009|| 3.69886e-009|| 3.58448e-009|| 3.33133e-009|| 3.10664e-009|| 3.32835e-009|| 0.00000000e+00 
|}

====DWD:====


deadtime_polynomial

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! 355 !!387!! 532 !! 532s !!607 !!1064 !!532NR !!607NR
|-
|0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00
|-
|0.01028|| 0.00911|| 0.01125|| 0.01035|| 0.0106|| 0.00565|| 0.01909|| 0.01967
|-
| -5.67908e-005|| -1.06116e-004|| -2.54198e-005|| -4.90022e-005|| -1.74222e-004|| -1.52262e-004|| -2.84002e-004|| -5.46145e-004
|-
|2.79558e-006|| 4.22246e-006|| 1.92937e-006|| 2.92869e-006|| 6.07998e-006|| 5.18758e-006|| 1.46501e-005|| 1.77376e-005
|-
| -3.51275e-008|| -5.49101e-008|| -2.36918e-008|| -4.06032e-008||  -7.152e-008|| -6.47338e-008|| -2.36541e-007|| -2.07544e-007
|-
|1.74121e-010|| 2.69571e-010|| 1.25287e-010|| 2.2237e-010|| 3.15939e-010|| 2.90982e-010|| 1.40431e-009|| 8.69015e-010
|}

deadtime_polynomial_error

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! 355 !!387!! 532 !! 532s !!607 !!1064 !!532NR !!607NR
|-
|0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00
|-
|7.59323e-004|| 8.23884e-004|| 8.10384e-004|| 8.55776e-004|| 7.47699e-004|| 7.3197e-004|| 0.00126|| 0.0014
|-
|5.70434e-005|| 6.12845e-005|| 6.10122e-005|| 6.42156e-005|| 5.42711e-005|| 5.53786e-005|| 1.14586e-004|| 9.82054e-005
|-
|47256e-006|| 1.56674e-006|| 1.57956e-006|| 1.65771e-006|| 1.35381e-006|| 1.43923e-006|| 3.5837e-006|| 9.82054e-005
|-
|1.56081e-008|| 1.64506e-008|| 1.67999e-008|| 1.75879e-008|| 1.38672e-008|| 1.53576e-008|| 4.59963E-008|| 2.33033e-008
|-
|5.82058e-011|| 6.07978e-011|| 6.28926e-011|| 6.57109e-011|| 4.99844e-011|| 5.76705e-011|| 2.07675e-010|| 8.09269e-011 
|}


====NOA:====


deadtime_polynomial

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! 355 !!355s!! 387 !! 407 !!532 !!532s !!607 !!1064!!532nf !!607 nf
|-
|0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00
|-
|1.06092|| 1.00873|| 1.11058|| 0.933790|| 1.00197|| 1.06733|| 1.00641|| 1.00000000e+00|| 1.11521|| 1.05884
|-
| -0.00728896|| -0.0115957|| -0.0147966|| -0.00380108||  0.00148616|| -0.00768021|| 0.00268613|| 0.00000000e+00|| -0.0109536|| -0.00540873
|-
|0.000317389|| 0.000331088|| 0.000539779|| 5.80439e-005|| 4.57138e-005|| 0.000339039|| 0.000147362|| 0.00000000e+00|| 0.000456574|| 0.000265290
|-
| -3.87839e-006|| -3.40992e-006|| -6.60296e-006|| 5.26286e-007||  -5.22506e-007|| -4.08859e-006|| -2.35784e-006|| 0.00000000e+00|| -5.83393e-006|| -3.13564e-006
|-
|1.82563e-008|| 1.42030e-008|| 3.04781e-008|| -4.27932e-009|| 3.88212e-009|| 1.87761e-008|| 1.48954e-008|| 0.00000000e+00|| 2.95591e-008|| 1.59031e-008
|}

deadtime_polynomial_error

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! 355 !!355s!! 387 !! 407 !!532 !!532s !!607 !!1064!!532nf !!607 nf
|-
|0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00|| 0.00000000e+00
|-
|0.0612802|| 0.0439066|| 0.0587489|| 0.0573334|| 0.0505785|| 0.0513614|| 0.0592882|| 0.00000000e+00|| 0.0521352|| 0.0636278
|-
|0.00516602|| 0.00367492|| 0.00492739|| 0.00544560|| 0.00426810|| 0.00426757||  0.00494777|| 0.00000000e+00|| 0.00422270|| 0.00521555
|-
|0.000149200|| 0.000105772|| 0.000142108|| 0.000176134|| 0.000123113|| 0.000122490|| 0.000141657|| 0.00000000e+00|| 0.000118962|| 0.000148686
|-
|1.76496e-006|| 1.24952e-006|| 1.68122e-006|| 2.32533e-006|| 1.45381e-006|| 1.44547e-006|| 1.66289e-006|| 0.00000000e+00|| 1.38414e-006|| 1.74773e-006
|-
|7.33270e-009|| 5.19014e-009|| 6.99029e-009|| 1.07603e-008|| 6.02924e-009|| 6.00153e-009|| 6.86117e-009|| 0.00000000e+00|| 5.68285e-009|| 7.23767e-009 
|}

===Software===
===Manuals===
Laser Manual [[Media:pollyxt_lasermanual.pdf]]

Laser Service Instruction - only for internal use (!!!) - [[Media:Inlite Service Manual Rev 1, 10.04.07.pdf]]




'''Übersicht für depolcal-multsys2.vi'''

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! !! Polly1v2 !!PollyXT_FMI!! PollyXT_arielle !! PollyXT_LACROS 
|-
|System ||10|| 5|| 5||5
|-
!Kanalbelegung
|-
|355|| -|| 0||0|| 0
|-
| 355s|| -|| 1|| 1||1
|-
|532|| 0||4|| 4|| 4
|-
|532s|| 1|| 5|| 5||  5
|-
!Transmissionsverhältnisse
|-
|D355|| -|| 0.78|| 0.69|| 0.97
|-
|D355s|| -|| 178.8|| 500|| 500
|-
|D532|| 0.92|| 0.90|| 1.09|| 1.02
|-
|D532s|| 2015.7|| 1751.4|| 500||500
|-
|-
!Stand: 27.03.18
|}

===History of places===

{| style="background:Gainsboro; color:Black; text-align:center" border="1" cellpadding="6" cellspacing="1"
|-
! Name!!Location!!Start!!Starttime!!End!!Endtime!!Long!!Lat!!asl!!v*!!dmol!!Caption
|-
|arielle||Polarstern||20121027||0000||20121126||2359||-27||0||0||0.09||0.0053||, RV Polarstern, Atlantic Ocean
|-
|arielle||Meteor||20130428||0000||20130523||2359||-50||20||83||0.09||0.0053||, RV Meteor, Atlantic Ocean
|-
|arielle||Melpitz||20130901||0000||20131031||2359||52||13||83||0.094||0.0053||, Melpitz, Germany
|-
|arielle||Polarstern||20140308||0000||20140413||2359||-27||0||0||0.09||0.0053||, RV Polarstern, Atlantic Ocean
|-
|arielle||Finokalia||20140617||0000||20140723||2359||26||35||245||0.09||0.0053||, Finokalia, Crete, Greece
|-
|arielle||Cabauw||20140930||0000||20141119||2359||52||5||-1||0.09||0.0053||, CESAR observatory, Cabauw, the Netherlands
|-
|arielle||Leipzig||20150312||0000||20150428||2359||51||12||125||0.09||0.0053||, Leipzig, Germany
|-
|arielle||Melpitz||20150429||0000||20150707||2359||52||13||83||0.09||0.0053||, Melpitz, Germany
|-
|arielle||Leipzig||20150709||0000||20150930||2359||51||12||125||0.09||0.0053||, Leipzig, Germany
|-
|arielle||Polarstern||20151029||0000||20151030||1515||-27||0||11||3.73E-02||0.0108||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20151030||2122||20151031||1515||-27||0||11||1.32E-01||0.01||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20151031||1625||20151106||1906||-27||0||11||1.07E-01||0.01||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20151106||1914||20151110||456||-27||0||11||1.62E-01||0.0098||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20151110||1847||20151112||1920||-27||0||11||1.09E-02||0.0109||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20151112||1930||20151123||1052||-27||0||11||3.31E-02||0.0099||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20151123||1420||20151201||603||-27||0||11||3.10E-01||0.0117||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20160410||1128||20160413||1127||-27||0||24||1.17E-01||0.007||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20160413||1128||20160417||1517||-27||0||24||1.17E-01||0.007||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20160417||1518||20160419||1829||-27||0||24||1.41E-01||0.007||, RV Polarstern, Atlantic Ocean
|-
|arielle||Polarstern||20160419||1834||20160511||1352||-27||0||24||1.43E-01||0.0085||, RV Polarstern, Atlantic Ocean
|-
|arielle||Leipzig||20160523||0000||20160930||2359||51||12||125||0.14||0.0119||, Leipzig, Germany
|-
|arielle||Polarstern||20161110||0000||20161231||0000||-27||0||24||0.14||0.0119||, RV Polarstern, Atlantic Ocean
|-
|arielle||Leipzig2||20170101||0000||20170130||0800||51||12||125||0.14||0.0119||, Leipzig, Germany
|-
|arielle||Melpitz||20170130||1000||20170317||0900||52||13||83||0.14||0.0119||, Melpitz, Germany
|-
|arielle||Leipzig||20170428||1200||20170519||2359||51||12||125||0.14||0.0119||, Leipzig, Germany
|-
|arielle||Arctic||20170522||0000||20170731||2359||82||11.5||0||2.28e-2||0.0119||, Polarstern, Arctic
|-
|arielle||Leipzig2||20170807||0000||20170814||0800||51||12||125||2.28e-2||0.0119||, Leipzig, Germany
|-
|arielle||Kosetice||20170814||1200||20171120||0800||50||15||535||9.67e-2||0.0186||, Kosetice, Czech Republic
|-
|arielle||Leipzig||20171124||1200||20180216||1400||51||12||125||9.67e-2||0.0186||, Leipzig, Germany
|-
|arielle||Polarstern||20180501||1834||20180610||1352||-27||0||24||9.67e-2||0.0085||, RV Polarstern, Atlantic Ocean
|-
|arielle||Leipzig3||20180611||0000||20990216||1400||51||12||125||9.67e-2||0.0186||, Leipzig, Germany
|}


and more here:

===Hardware===

====Triggerplatine für PollyXT_IfT und _FMI====
Diese Platine wandelt einen Laserpuls (10 MBd Faserkoppler) in 4x50 Ohm Triggerausänge (2.5V) um. 
Zusätzlich stellt sie ein Verzögerungsmodul bereit, mit dem der Lampentrigger des Lasers in einen Kameratrigger verwandelt wird. Die Verzögerung ist über LAN einstellbar.
 Board: [[Media:PCB_cameradely_pollyxt.pdf]]
 Schematic: [[Media:SCHEMATIC_cameradely_pollyxt.pdf]]

Die Mitten-Höhe des ersten Höhenbins bestimmt durch Ronny für 
  PollyXT_FMI: 69 m  (Messung)
  PollyXT_Korea: 57 m (sollte so sein wie PollyXT_FMI, jedoch ohne die 90 ns am Anfang, da die Photodiode direkt triggert.)
  PollyXT_IFT: 69 m  (sollte so sein wie PollyXT_FMI)

Die Bestimmung erfolgte Komponentenweise. 
Optischer -> elektronischer Trigger: mit Hilfe von Photodiode.
Das Trigger-Delay der P7882 Karten wurde mit Hilfe eines Frequenzgenerators bestimmt(Rechteckimpulse an Trigger und Signaleingang).

  [[image:trigger_delay_pollyxt_fmi.png]]
 
NEU! NUEVO! NEW! 
 Bestimmung der ersten Höhe mit Volker Freudenthalerschen Methode.
 Wir haben einen langen Lichtleiter und benutzen diesen um Licht direkt in Empfänger einzukoppeln.
 Diesen Lichtleiter haben wir dann nach und nach verlängert, bis wir den Übergang von einem zum nächsten bin hatten.
Das war bei x=18 m der Fall. Somit war der Übergang von bin 1 zu bin 2 bei 88 m. '''Folglich ist die MITTE des NULLTEN bin bei 43 m.'''  
 [[File:sketch_first_height_k.png]]

===Optik===
Hier sind die ZEMAX files für den Empfänger im PollyXT_IfT. Für jeden Kanal gibt es einzelne Files. Jedoch sind die Oberflächeneigenschaften der dicroitischen Strahlteiler noch "ideal". Polarisationsrechnungen sind demnach noch nicht möglich.
  [[Media:receiver_pollyxt_ift_neu.zip]]


=====PollyXT-LACROS=====
Verbaute Filter und Linsen

  Kollimator:
  LA1907,LA1031 (AR coating 355-1064, Garbsen)
  Abstand von der Blende: 56 mm
  N/R: 2 x plan-convex, f=30, als Kondensorpaar, 1/2", Thorlabs, Coating-A

  355 Transmitted: 354.72/1nm
  IF PO# 2012-10338, Lot# 72268, S/N: 4
  Lens: LA1401-A

  355 Reflected: 354.72/1nm
  IF PO# 2012-10338, Lot# 72268, S/N: 5
  Lens: LA1401-A

  387: 386.69/0.3nm
  IF PO# 2013-11637, Lot# 0514, WO#: 100753/1, S/N: 1
  Lens: LA1401-A

  407: 407.48/1nm
  IF PO# 2011-111030, Lot# 11066-4111, S/N: 8
  Lens: LA1401-A

  532 Transmitted: 532.08/1nm
  IF PO# 2013-11637, Lot# 100829, WO#: 100829/1, S/N: 1
  Lens: LA1401-A

  532 Reflected: 532.08/1nm
  IF PO# 2013-11637, Lot# 100829, WO#: 100829/1, S/N: 2
  Lens: LA1401-A

  607: 607.4/0.3 nm
  IF PO# 2013-11637, Lot# 100825, WO#: 100825/1, S/N: 1
  Lens: LA1401-A

  1064: 1064.15/1 nm
  IF PO# 2012-10338, Lot# 2612, WO#: 72642/1, S/N: 1
  Lens: LA??????-C , p-c. 100 mm

  355 NR: 354.72/1.0 nm
  IF PO# 2013-11637, Lot# 100478, WO#: 100478/1, S/N: ?
  Lens: none (but spot ~10 mm)

  387 NR: 386.69/0.3 nm
  IF PO# 2012-103338, Lot# 73009, S/N: 1
  Lens: none

  532 NR: 532.08/1.0 nm
  IF F-NB-0013080-L, Lot# 100632, WO#: 100632/1, S/N: 4
  Lens: none

  607 NR: 607.4/0.3 nm
  IF PO# F-NB-0013081-L, Lot# 101276, WO#: 101276/1, S/N: 1
  Lens: none (but spot ~11 mm)



Abstand Lens-tube -> Linsenrückseite (plane Seite) = Abstand Lenstube bis zum Einbauring der Linse
  355T: 45 mm
  355R: 44 mm
  387 : 44 mm
  407 : 44 mm
  532T: 37.3 mm
  532R: 37.3 mm
  607 : 37.3 mm
  1064:


===Service reports===
Service Reports for lasers 28. Juni 2011 
  [[Media:inspection_IH0110_before_service_110628.pdf]]
  [[Media:inspection_IH0196_before_service_110628.pdf]]
  [[Media:service_report_laser_head_IH0110_1107_04_110721.pdf]]
  [[Media:service_report_laser_head_IH0196_110704.pdf]]
  [[Media:service_report_laser_head_IH0196_1107_21_110802.pdf]]
  [[Media:IH6987-1_18072017_TROPOS_WARRANTY.pdf]] -->
