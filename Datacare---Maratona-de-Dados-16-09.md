### Accu-Breast

O falso-positivo na mamografia causa ansiedade no paciente e gera custos desnecessários. A literatura científica mostra que: 55-85% das biópsias são desnecessárias porque resultam em lesões benignas 54% dos oncologistas estão insatisfeitos com a demora excessiva dos resultados de biópsia de mama A biópsia é um dos grandes gargalos do sistema, já que a paciente passa 77 dias, esperando após a consulta especializada para agendar a biópsia e ter o resultado. Esses 77 dias representam mais metade dos 142 dias de espera em média entre a consulta na atenção básica e o diagnóstico. Então, estamos propondo uma forma de diminuir a sobrecarga de análises diagnósticas e o intervalo entre o diagnóstico e o início do tratamento.

Confirmamos o achado da literatura, analisando os registros dos Siscan do ES. Em média, 15% dos resultados de mamografia são lesões malignas. Dessas 15% possivelmente encaminhadas para biópsia, 42% tiveram resultado de lesão benigna.

Com base nesse cenário, criamos um algoritmo de classificação: o Accu-Breast, em que o médico poderá adicionar características da paciente, caso ela tem histórico familiar de câncer e se ela usa terapia hormonal, e as características do exame mamográfico.

O médico terá com a aplicação, a probabilidade do resultado da mamografia ser um verdadeiro-positivo, e assim predizer com maior precisão a chance de ser câncer de mama e a necessidade de encaminhamento real para biopsia. O modelo de Machine Learning utilizado, se baseia no algoritmo de Naive Bayes, com a combinação de métodos de Balanceamento(Undersampling). Para treinar o modelo utilizamos a base de dados de Mamografia do Siscan com os resultados em bi-rads, em combinação com os parâmetros:

Prevalência Sensibilidade Especificidade Histórico Familiar Uso de reposição hormonal

Escolhemos estes como piloto. Existem outras variáveis relacionadas a prediçao de diagnóstico descritas na literatura, que poderao ser adicionadas.

Para o treino também, randomizamos os valores dos parâmetros mencionados, com base nos intervalos de confiança consultados na literatura, afim de determinar o diagnóstico.

Conseguimos alcançar um recall de 90%, onde a proporção de positivos identificados é realmente correta, um AUC de 0.90 e acurácia de 87%.

O Accu-Breast é de fácil implementação e irá auxiliar a tomada de decisão médica, e assim, aumentar a eficiência dos encaminhamentos para biópsia após resultado de mamografia e reduzir o intervalo entre diagnóstico e tratamento.

Grupo do Projeto:

Paulo Graciano - Cientista de Dados
Isandra Meirelles - Avaliação de Tecnologias de Saúde
Julia Rosental - Área da Saúde
Francieli Oliveira - Área da Saúde