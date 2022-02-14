 1  if TemDificuldadeParaSeCurvarAjoelharOuAgachar in {Não sabe/Não respondeu Não tem dificuldade (faz a atividade sem esforço) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 2 elseif TemDificuldadeParaSeCurvarAjoelharOuAgachar in {Não consegue Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho)} then node 3 else Não
 
 2  if TemDificuldadeParaEstenderUmOuOsDoisBraosAcimaDosOmbros=Não tem dificuldade (faz a atividade sem esforço) then node 4 elseif TemDificuldadeParaEstenderUmOuOsDoisBraosAcimaDosOmbros in {Não consegue Não sabe/Não respondeu Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 5 else Não
 
 3  if AoSairDeCasaTemPreocupaoComADificuldadePsubirEmTransportePblico in {NA NS/NR Não} then node 6 elseif AoSairDeCasaTemPreocupaoComADificuldadePsubirEmTransportePblico=Sim then node 7 else Sim
 
 4  if DuranteOltimoMsTomouRemdioParaDormir in {1 ou 2 vezes por semana Menos de uma vez por semana Não} then node 8 elseif DuranteOltimoMsTomouRemdioParaDormir in {3 ou mais vezes por semana Não sabe/Não respondeu} then node 9 else Não
 
 5  if TomaRemdioParaHipertenso in {NA Não} then node 10 elseif TomaRemdioParaHipertenso=Sim then node 11 else Sim
 
 6  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Muito boa ou excelente Não sabe/Não respondeu Regular} then node 12 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Muito Ruim Ruim} then node 13 else Sim
 
 7  if JTeveDiagnsticoDeDepresso in {Não Não sabe/Não respondeu} then node 14 elseif JTeveDiagnsticoDeDepresso=Sim then node 15 else Sim
 
 8  if Nosltimos3MesesPerdeuPesoSemFazerNenhumaDieta in {Não Não sabe/Não respondeu} then node 16 elseif Nosltimos3MesesPerdeuPesoSemFazerNenhumaDieta=Sim then node 17 else Não
 
 9  if AoSairDeCasaTemPreocupaoComADificuldadePsubirEmTransportePblico in {NA NS/NR Não} then node 18 elseif AoSairDeCasaTemPreocupaoComADificuldadePsubirEmTransportePblico=Sim then node 19 else Sim
 
 10  if AoSairDeCasaTemPreocupaoComADificuldadePsubirEmTransportePblico in {NA NS/NR} then node 20 elseif AoSairDeCasaTemPreocupaoComADificuldadePsubirEmTransportePblico in {Não Sim} then node 21 else Não
 
 11  if Idade<59.5 then node 22 elseif Idade>=59.5 then node 23 else Sim
 
 12  if JTeveDiagnsticoDeArtriteOuReumatismo in {Não Não sabe/Não respondeu} then node 24 elseif
 JTeveDiagnsticoDeArtriteOuReumatismo=Sim then node 25 else Sim
 
 13  if ComoAvaliaAQualidadeDoSeuSono in {Muito Ruim Regular} then node 26 elseif ComoAvaliaAQualidadeDoSeuSono in {Boa Muito boa Ruim} then node 27 else Sim
 
 14  if DegeneraooMaculardegeneraoDaMcula in {NA NS/NR Não} then node 28 elseif DegeneraooMaculardegeneraoDaMcula=Sim then node 29 else Sim
 
 15  if JTeveInfartoDoCorao=Não then node 30 elseif JTeveInfartoDoCorao=Sim then node 31 else Sim
 
 16  if TemDificuldadeParaSeCurvarAjoelharOuAgachar=Não tem dificuldade (faz a atividade sem esforço) then node 32 elseif TemDificuldadeParaSeCurvarAjoelharOuAgachar=Tem pequena dificuldade (só faz a atividade com algum esforço) then node 33 else Não
 
 17  if AoSairDeCasaTemPreocupaoComADificuldadePsubirEmTransportePblico in {NA NS/NR Não} then node 34 elseif AoSairDeCasaTemPreocupaoComADificuldadePsubirEmTransportePblico=Sim then node 35 else Não
 
 18  if TemDificuldadeParaSubirUMLanceDeEscadasSemPararOuDescansar in {Não consegue Não sabe/Não respondeu Não tem dificuldade (faz a atividade sem esforço) Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho)} then node 36 elseif
 TemDificuldadeParaSubirUMLanceDeEscadasSemPararOuDescansar=Tem pequena dificuldade (só faz a atividade com algum esforço) then node 37 else Não
 
 19  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Muito Ruim Muito boa ou excelente} then node 38 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Regular Ruim} then node 39 else Sim
 
 20  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Muito Ruim} then node 40 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Muito boa ou excelente Regular Ruim} then node 41 else Não
 
 21  if DegeneraooMaculardegeneraoDaMcula in {NA Sim} then node 42 elseif DegeneraooMaculardegeneraoDaMcula in {NS/NR Não} then node 43 else Sim
 
 22  if TemDificuldadeParaFicarSentadoPorAproximadamenteDuasHoras in {Não tem dificuldade (faz a atividade sem esforço) Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho)} then node 44 elseif TemDificuldadeParaFicarSentadoPorAproximadamenteDuasHoras in {Não consegue Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 45 else Sim
 
 23  if GlaucomaOuSuspeitaDeGlaucoma in {NA Não} then node 46 elseif GlaucomaOuSuspeitaDeGlaucoma in {NS/NR Sim} then node 47 else Sim
 
 24  if Idade<70.5 then node 48 elseif Idade>=70.5 then node 49 else Não
 
 25  if TemDificuldadeParaEstenderUmOuOsDoisBraosAcimaDosOmbros in {Não tem dificuldade (faz a atividade sem esforço) Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho)} then node 50 elseif TemDificuldadeParaEstenderUmOuOsDoisBraosAcimaDosOmbros in {Não consegue Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 51 else Sim
 
 26  if TemDificuldadeParaFicarSentadoPorAproximadamenteDuasHoras in {Não consegue Não tem dificuldade (faz a atividade sem esforço)} then node 52 elseif TemDificuldadeParaFicarSentadoPorAproximadamenteDuasHoras in {Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 53 else Sim
 
 27  if ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Boa Regular} then node 54 elseif ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Muito Ruim Muito boa ou excelente Ruim} then node 55 else Sim
 
 28  if JTeveDiagnsticoDeProblemaCrnicoDeColuna=Não sabe/Não respondeu then node 56 elseif JTeveDiagnsticoDeProblemaCrnicoDeColuna in {Não Sim} then node 57 else Sim
 
 29  class = Não
 
 30  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Muito Ruim} then node 58 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Muito boa ou excelente Regular Ruim} then node 59 else Sim
 
 31  if RetinopatiaDiabticadiabetesNosOlhos=NS/NR then node 60 elseif RetinopatiaDiabticadiabetesNosOlhos in {NA Não Sim} then node 61 else Sim
 
 32  if AlgumMdicoJLheDiagnosticouComPressoAlta=Não then node 62 elseif AlgumMdicoJLheDiagnosticouComPressoAlta in {Não sabe/Não respondeu Sim} then node 63 else Não
 
 33  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Muito boa ou excelente Regular} then node 64 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Muito Ruim Ruim} then node 65 else Não
 
 34  if JTeveDiagnsticoDeAVCderrame=Não then node 66 elseif JTeveDiagnsticoDeAVCderrame=Sim then node 67 else Não
 
 35  if ComQueFrequnciaSentiuQueNoConseguiriaLevarAsCoisasAdiante in {A maior parte do tempo Nunca ou raramente (menos de 1 dia) Poucas vezes (1-2 dias)} then node 68 elseif ComQueFrequnciaSentiuQueNoConseguiriaLevarAsCoisasAdiante=Algumas vezes (3-4 dias) then node 69 else Sim
 
 36  if JTeveDiagnsticoDeArtriteOuReumatismo in {Não Não sabe/Não respondeu} then node 70 elseif JTeveDiagnsticoDeArtriteOuReumatismo=Sim then node 71 else Não
 
 37  if ComoAvaliaAQualidadeDoSeuSono=Muito Ruim then node 72 elseif ComoAvaliaAQualidadeDoSeuSono in {Boa Muito boa Regular Ruim} then node 73 else Sim
 
 38  class = Sim
 
 39  if ComoAvaliaAQualidadeDoSeuSono in {Boa Ruim} then node 74 elseif ComoAvaliaAQualidadeDoSeuSono in {Muito Ruim Muito boa Regular} then node 75 else Sim
 
 40  if ComoAvaliaAQualidadeDoSeuSono=Boa then node 76 elseif ComoAvaliaAQualidadeDoSeuSono in {Muito boa Regular Ruim} then node 77 else Não
 
 41  if Idade<50.5 then node 78 elseif Idade>=50.5 then node 79 else Não
 
 42  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Muito Ruim Regular Ruim} then node 80 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Muito boa ou excelente Não sabe/Não respondeu} then node 81 else Não
 
 43  if ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Boa Regular} then node 82 elseif ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Muito Ruim Muito boa ou excelente Ruim} then node 83 else Sim
 
 44  if ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Boa Muito boa ou excelente Ruim} then node 84 elseif ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Muito Ruim Regular} then node 85 else Sim
 
 45  class = Sim
 
 46  if TemDificuldadeParaSubirUMLanceDeEscadasSemPararOuDescansar in {Não consegue Não sabe/Não respondeu Não tem dificuldade (faz a atividade sem esforço) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 86 elseif TemDificuldadeParaSubirUMLanceDeEscadasSemPararOuDescansar=Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho) then node 87 else Sim
 
 47  class = Sim
 
 48  if JTeveDiagnsticoDeDepresso=Não then node 88 elseif JTeveDiagnsticoDeDepresso in {Não sabe/Não respondeu Sim} then node 89 else Não
 
 49  if QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {3 ou mais anos Menos de 1 ano} then node 90 elseif QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {1 a 2 anos Nunca fez} then node 91 else Sim
 
 50  class = Sim
 
 51  if TemDificuldadeParaSubirUMLanceDeEscadasSemPararOuDescansar=Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho) then node 92 elseif TemDificuldadeParaSubirUMLanceDeEscadasSemPararOuDescansar in {Não consegue Não tem dificuldade (faz a atividade sem esforço) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 93 else Sim
 
 52  if QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {1 a 2 anos 3 ou mais anos} then node 94 elseif QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {Menos de 1 ano Nunca fez} then node 95 else Não
 
 53  if FezACirurgiaDeCatarata in {NA Sim} then node 96 elseif FezACirurgiaDeCatarata in {NS/NR Não} then node 97 else Sim
 
 54  if AlgumMdicoJLheDiagnosticouComDiabetes=Não then node 98 elseif AlgumMdicoJLheDiagnosticouComDiabetes=Sim then node 99 else Sim
 
 55  if Nosltimos3MesesPerdeuPesoSemFazerNenhumaDieta=Não sabe/Não respondeu then node 100 elseif Nosltimos3MesesPerdeuPesoSemFazerNenhumaDieta in {Não Sim} then node 101 else Sim
 
 56  class = Não
 
 57  if ComQueFrequnciaSentiuQueNoConseguiriaLevarAsCoisasAdiante=Não sabe/Não respondeu then node 102 elseif ComQueFrequnciaSentiuQueNoConseguiriaLevarAsCoisasAdiante in {A maior parte do tempo Algumas vezes (3-4 dias) Nunca ou raramente (menos de 1 dia) Poucas vezes (1-2 dias)} then node 103 else Sim
 
 58  if DegeneraooMaculardegeneraoDaMcula=NS/NR then node 104 elseif DegeneraooMaculardegeneraoDaMcula in {NA Não Sim} then node 105 else Sim
 
 59  if JTeveDiagnsticoDeAsma=Não then node 106 elseif JTeveDiagnsticoDeAsma=Sim then node 107 else Sim
 
 60  class = Não
 
 61  class = Sim
 
 62  class = Não
 
 63  if TemDificuldadeParaSubirUMLanceDeEscadasSemPararOuDescansar in {Não consegue Não sabe/Não respondeu Não tem dificuldade (faz a atividade sem esforço) Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho)} then node 108 elseif
 TemDificuldadeParaSubirUMLanceDeEscadasSemPararOuDescansar=Tem pequena dificuldade (só faz a atividade com algum esforço) then node 109 else Não
 
 64  if Idade<73.5 then node 110 elseif Idade>=73.5 then node 111 else Não
 
 65  if Idade<55 then node 112 elseif Idade>=55 then node 113 else Sim
 
 66  if QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {1 a 2 anos Nunca fez Não sabe/Não respondeu} then node 114 elseif QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {3 ou mais anos Menos de 1 ano} then node 115 else Não
 
 67  class = Sim
 
 68  if TemDificuldadeParaCaminhar100MetrosumaQuadraquarteiro in {Não consegue Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 116 elseif TemDificuldadeParaCaminhar100MetrosumaQuadraquarteiro=Não tem dificuldade (faz a atividade sem esforço) then node 117 else Sim
 
 69  class = Sim
 
 70  if Idade<61.5 then node 118 elseif Idade>=61.5 then node 119 else Não
 
 71  if ComoAvaliaAQualidadeDoSeuSono in {Boa Regular} then node 120 elseif ComoAvaliaAQualidadeDoSeuSono in {Muito Ruim Muito boa Ruim} then node 121 else Sim
 
 72  class = Não
 
 73  class = Sim
 
 74  class = Não
 
 75  class = Sim
 
 76  if QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {1 a 2 anos 3 ou mais anos Nunca fez} then node 122 elseif QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista=Menos de 1 ano then node 123 else Não
 
 77  class = Sim
 
 78  class = Sim
 
 79  if TemDificuldadeParaEstenderUmOuOsDoisBraosAcimaDosOmbros=Não consegue then node 124 elseif TemDificuldadeParaEstenderUmOuOsDoisBraosAcimaDosOmbros in {Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 125 else Não
 
 80  if Idade<67.5 then node 126 elseif Idade>=67.5 then node 127 else Não
 
 81  class = Sim
 
 82  if Idade<71.5 then node 128 elseif Idade>=71.5 then node 129 else Sim
 
 83  if AlgumMdicoJLheDiagnosticouComPressoAlta=Não then node 130 elseif
 AlgumMdicoJLheDiagnosticouComPressoAlta=Sim then node 131 else Sim
 
 84  if ComoAvaliaAQualidadeDoSeuSono=Boa then node 132 elseif ComoAvaliaAQualidadeDoSeuSono in {Muito  Ruim Muito boa Regular Ruim} then node 133 else Sim
 
 85  class = Sim
 
 86  if QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {1 a 2 anos 3 ou mais anos} then node 134 elseif QuandoFoiAltimaVezQueFezExameDeVistaComOftalmologista in {Menos de 1 ano Nunca fez} then node     135 else Não
 
 87  class = Sim
 
 88  if ComoAvaliaAQualidadeDoSeuSono in {Boa Muito Ruim Muito boa Não sabe/Não respondeu} then node 136 elseif ComoAvaliaAQualidadeDoSeuSono in {Regular Ruim} then node 137 else Não
 
 89  class = Sim
 
 90  if JTeveDiagnsticoDeColesterolAlto=Não then node 138 elseif JTeveDiagnsticoDeColesterolAlto=Sim then node 139 else Não
 
 91  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Muito boa ou excelente} then node 140 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente=Regular then node 141 else Sim
 
 92  class = Não
 
 93  class = Sim
 
 94  if ComQueFrequnciaSentiuQueNoConseguiriaLevarAsCoisasAdiante in {A maior parte do tempo Nunca ou raramente (menos de 1 dia)} then node 142 elseif ComQueFrequnciaSentiuQueNoConseguiriaLevarAsCoisasAdiante in {Não sabe/Não respondeu Poucas vezes (1-2 dias)} then node 143 else Não
 
 95  class = Não
 
 96  if JTeveDiagnsticoDeCncer=Não then node 144 elseif JTeveDiagnsticoDeCncer=Sim then node 145 else Sim
 
 97  class = Sim
 
 98  if FezACirurgiaDeCatarata in {NA Não Sim} then node 146 elseif FezACirurgiaDeCatarata=NS/NR then node     147 else Não
 
 99  class = Sim
 
100  class = Não

101  if FazUsoDeAlgumMedicamentoDeUsoRegularContnuo=Não then node 148 elseif FazUsoDeAlgumMedicamentoDeUsoRegularContnuo=Sim then node 149 else Sim

102  class = Não

103  class = Sim

104  class = Não

105  if JFezCirurgiaParaTrocarAArticulaoDaBaciaquadril=Sim, trocou as duas articulacoes then node 150 elseif JFezCirurgiaParaTrocarAArticulaoDaBaciaquadril in {Não Sim, trocou uma das articulacoes} then node 151 else Sim

106  if Nosltimos3MesesPerdeuPesoSemFazerNenhumaDieta=Não sabe/Não respondeu then node 152 elseif Nosltimos3MesesPerdeuPesoSemFazerNenhumaDieta in {Não Sim} then node 153 else Sim

107  class = Não

108  class = Não

109  class = Sim

110  class = Não

111  class = Sim

112  class = Sim

113  class = Não

114  if ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Boa Muito boa ou excelente Ruim} then node 154 elseif ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Muito Ruim Regular} then node 155 else Não

115  class = Não

116  class = Não

117  class = Sim

118  if TemDificuldadeParaFicarSentadoPorAproximadamenteDuasHoras in {Não consegue Não tem dificuldade (faz a atividade sem esforço) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 156 elseif TemDificuldadeParaFicarSentadoPorAproximadamenteDuasHoras=Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho) then node 157 else Não

119  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Ruim} then node 158 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Muito Ruim Muito boa ou excelente Regular} then node 159 else Sim

120  if ComQueFrequnciaSentiuQueNoConseguiriaLevarAsCoisasAdiante in {Algumas vezes (3-4 dias) Poucas vezes (1-2 dias)} then node 160 elseif ComQueFrequnciaSentiuQueNoConseguiriaLevarAsCoisasAdiante in {A maior parte do tempo Nunca ou raramente (menos de 1 dia) Não sabe/Não respondeu} then node 161 else Sim

121  class = Sim

122  class = Não

123  class = Sim

124  class = Sim

125  class = Não

126  class = Não

127  class = Sim

128  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Muito boa ou excelente Regular} then node 162 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Muito Ruim Ruim} then node 163 else Não

129  class = Sim

130  class = Sim

131  class = Não

132  class = Sim

133  if ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Boa Ruim} then node 164 elseif ComoAvaliaSuaVisoParaEnxergarDeLongeMesmoUsandoculosOuLente in {Muito boa ou excelente Regular} then node 165 else Sim

134  class = Sim

135  class = Não

136  class = Não

137  if ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Boa Muito Ruim} then node 166 elseif ComoAvaliaSuaVisoParaEnxergarDePertoMesmoUsandoculosOuLente in {Regular Ruim} then node 167 else Sim

138  if TemDificuldadeParaCaminhar100MetrosumaQuadraquarteiro in {Não consegue Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho)} then node 168 elseif TemDificuldadeParaCaminhar100MetrosumaQuadraquarteiro in {Não tem dificuldade (faz a atividade sem esforço) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 169 else Sim

139  class = Não

140  class = Sim

141  class = Não

142  class = Não

143  class = Sim

144  class = Sim

145  class = Não

146  class = Não

147  class = Sim

148  if TemDificuldadeParaFicarSentadoPorAproximadamenteDuasHoras=Tem grande dificuldade (só faz a atividade com muito esforço, mas só consegue fazer sozinho) then node 170 elseif TemDificuldadeParaFicarSentadoPorAproximadamenteDuasHoras in {Não consegue Não tem dificuldade (faz a atividade sem esforço) Tem pequena dificuldade (só faz a atividade com algum esforço)} then node 171 else Sim

149  class = Sim

150  class = Não

151  class = Sim

152  class = Não

153  if FazUsoDeAlgumMedicamentoDeUsoRegularContnuo=Não then node 172 elseif FazUsoDeAlgumMedicamentoDeUsoRegularContnuo=Sim then node 173 else Sim

154  class = Não

155  class = Sim

156  class = Não

157  class = Sim

158  class = Não

159  class = Sim

160  class = Não

161  class = Sim

162  class = Não

163  class = Sim

164  class = Não

165  class = Sim

166  class = Sim

167  class = Não

168  class = Não

169  class = Sim

170  class = Não

171  class = Sim

172  class = Não

173  class = Sim