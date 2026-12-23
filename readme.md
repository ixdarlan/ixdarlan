## Darlan Alencar

Bacharel em Ciência da Computação pela UNIFESO (2022–2025) · Teresópolis, RJ

Uso dados abertos e simulação para reproduzir resultados clássicos da física e das ciências da Terra, do decaimento radioativo ao bóson Z. Em cada trabalho, os números obtidos são comparados com os valores de referência, e a análise pode ser refeita do zero, com código testado e figuras explicadas.

### Interesses

- **Simulação estocástica e métodos numéricos:** Monte Carlo, processos binomiais, equações de Bateman, Euler e Runge–Kutta.
- **Análise de dados científicos abertos:** catálogos sísmicos, cosmologia observacional e física de partículas.
- **Visualização científica:** figuras que se leem sozinhas, com legendas e incertezas.
- **Software reproduzível:** C# e .NET, testes automatizados e integração contínua.

### Trabalhos

<table>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ixdarlan/SimuladorDecRad"><img src="https://raw.githubusercontent.com/ixdarlan/SimuladorDecRad/main/docs/img/simulacao-papel.png" alt="Aba Simulação do DecRad: contagem de núcleos sorteada ao lado da curva exponencial, em gráfico que imita papel milimetrado" width="100%"></a>
</td>
<td valign="top">

**[DecRad: simulador de decaimento radioativo](https://github.com/ixdarlan/SimuladorDecRad)**<br>
<sub>C# · .NET Framework 4.8 · Windows Forms</sub>

Nasceu na graduação com o título *Aplicação de Programação no Estudo do Decaimento Radioativo: uma abordagem visual*. Sorteia o decaimento de cada núcleo pela distribuição binomial e o compara com a lei exponencial e com os métodos de Euler e Runge–Kutta. Repete o experimento até 10 mil vezes (Monte Carlo) e resolve cadeias pelas equações de Bateman, como a do molibdênio-99 usado em hospitais. Gera relatório em PDF com legendas no padrão ABNT.

</td>
</tr>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ixdarlan/terremotos-usgs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ixdarlan/terremotos-usgs/main/figuras/mapa-escuro.png"><img src="https://raw.githubusercontent.com/ixdarlan/terremotos-usgs/main/figuras/mapa-claro.png" alt="Mapa-múndi com 173 mil terremotos alinhados ao longo das bordas das placas tectônicas" width="100%"></picture></a>
</td>
<td valign="top">

**[O que 173 mil terremotos revelam sobre a Terra](https://github.com/ixdarlan/terremotos-usgs)**<br>
<sub>Catálogo do USGS, 2000–2024 · C# · .NET 10</sub>

Os terremotos de magnitude 4,5 ou mais desenham as placas tectônicas. A lei de Gutenberg-Richter sai com b = 1,09, as réplicas de Tōhoku seguem a lei de Omori com p = 1,00 ± 0,03, e dois eventos (Sumatra e Tōhoku) concentram 38% da energia liberada em 25 anos.

</td>
</tr>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ixdarlan/lei-de-hubble-supernovas"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ixdarlan/lei-de-hubble-supernovas/main/figuras/lei-de-hubble-escuro.png"><img src="https://raw.githubusercontent.com/ixdarlan/lei-de-hubble-supernovas/main/figuras/lei-de-hubble-claro.png" alt="Velocidade de afastamento contra distância de 277 supernovas, alinhadas numa reta" width="100%"></picture></a>
</td>
<td valign="top">

**[A expansão do universo medida com supernovas](https://github.com/ixdarlan/lei-de-hubble-supernovas)**<br>
<sub>Catálogo Pantheon+ · C# · .NET 10</sub>

Com 1.701 medições públicas de supernovas: constante de Hubble de 73,2 km/s por megaparsec, universo com cerca de 12,4 bilhões de anos e expansão acelerada, com a energia escura respondendo por cerca de 65% do universo.

</td>
</tr>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ixdarlan/boson-z-dados-cern"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ixdarlan/boson-z-dados-cern/main/figuras/espectro-escuro.png"><img src="https://raw.githubusercontent.com/ixdarlan/boson-z-dados-cern/main/figuras/espectro-claro.png" alt="Histograma da massa invariante de 100 mil pares de múons, com os picos de várias partículas e do bóson Z" width="100%"></picture></a>
</td>
<td valign="top">

**[Descobrindo o bóson Z com dados abertos do CERN](https://github.com/ixdarlan/boson-z-dados-cern)**<br>
<sub>CMS Open Data · C# · .NET 10</sub>

O espectro de massa invariante de 100 mil pares de múons do LHC mostra partículas descobertas entre 1961 e 1983. O ajuste do pico do Z dá massa de 90,75 ± 0,04 GeV, a 0,5% do valor de referência, e largura natural de 2,83 ± 0,25 GeV.

</td>
</tr>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ixdarlan/simulador-reforma-tributaria"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ixdarlan/simulador-reforma-tributaria/main/docs/imagens/mercadoria-escuro.png"><img src="https://raw.githubusercontent.com/ixdarlan/simulador-reforma-tributaria/main/docs/imagens/mercadoria-claro.png" alt="Janela do Simulador da Reforma Tributária: a venda descrita à esquerda e, à direita, o preço em cada período de 2026 a 2033" width="100%"></picture></a>
</td>
<td valign="top">

**[Simulador da Reforma Tributária](https://github.com/ixdarlan/simulador-reforma-tributaria)**<br>
<sub>Programa para Windows · C# · .NET 10 · WPF</sub>

Calcula os impostos de uma venda hoje e em cada etapa da reforma, até 2033, com a conta e a norma de cada número. O que ainda é projeção aparece separado do que já é lei. Na comparação com a calculadora oficial da Receita Federal, 1.648 valores de CBS, IBS e Imposto Seletivo saíram iguais, sem nenhuma diferença.

</td>
</tr>
</table>
