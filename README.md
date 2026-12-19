# Revisão-Aulas-BootCamp
Revisão das Aulas de BootCamp



RELATÓRIO TÉCNICO: PROJETOS PRÁTICOS DE CIBERSEGURANÇA
Temas:
1. Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger.
2. GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades.
3. Auditoria de Ataques de Força Bruta utilizando Kali Linux e Medusa.





1. INTRODUÇÃO
A cibersegurança é uma área da tecnologia da informação dedicada à proteção de sistemas, redes, dispositivos e informações contra ameaças digitais. Com o crescimento da utilização de serviços online e o aumento da quantidade de dados armazenados digitalmente, tornou-se essencial desenvolver mecanismos capazes de identificar, prevenir e combater ataques cibernéticos.

Entre as ameaças mais comuns estão os malwares, os ataques de força bruta e a exploração de vulnerabilidades em sistemas e aplicações. Essas ameaças podem comprometer informações pessoais, credenciais de acesso e dados corporativos.

Este relatório apresenta três projetos práticos relacionados à cibersegurança. O primeiro aborda a simulação de um malware de captura de dados utilizando Python, permitindo compreender como informações podem ser coletadas indevidamente e quais medidas ajudam a prevenir esse tipo de ameaça.

O segundo apresenta o GuardAI, um conceito de agente inteligente voltado à análise de vulnerabilidades e ao apoio na identificação de riscos de segurança.

Por fim, o terceiro projeto aborda a auditoria de senhas por meio de técnicas de força bruta, utilizando Kali Linux e a ferramenta Medusa, com o objetivo de compreender como esse tipo de ataque funciona e quais mecanismos podem ser implementados para proteger sistemas contra tentativas de acesso não autorizado.

Os projetos possuem caráter educacional e devem ser desenvolvidos exclusivamente em ambientes controlados e autorizados.
2. PROJETO 1 — SIMULANDO UM MALWARE DE CAPTURA DE DADOS SIMPLES EM PYTHON E APRENDENDO A SE PROTEGER
2.1. Objetivo
O objetivo deste projeto é compreender o funcionamento básico de programas maliciosos capazes de capturar informações inseridas pelos usuários, utilizando a linguagem Python para desenvolver uma simulação educacional.

A proposta também busca demonstrar os riscos relacionados à exposição de informações pessoais e credenciais, além de apresentar medidas preventivas contra esse tipo de ameaça.
2.2. Fundamentação teórica
Malware é um termo utilizado para identificar softwares desenvolvidos com intenções maliciosas, como roubar informações, comprometer sistemas, espionar atividades ou permitir acessos não autorizados.

Uma das categorias de malware é o chamado keylogger, que consiste em um programa capaz de registrar informações digitadas pelo usuário.

Dependendo de sua implementação, esse tipo de software pode capturar informações sensíveis, como:
- Nomes de usuário.
- Senhas.
- Informações pessoais.
- Dados digitados em formulários.
- Informações confidenciais.
Esses programas representam um risco significativo porque podem funcionar sem que o usuário perceba, principalmente quando são instalados por meio de arquivos suspeitos ou programas comprometidos.
2.3. Desenvolvimento do projeto
Para desenvolver uma simulação educacional, pode-se utilizar Python, uma linguagem de programação bastante utilizada em automação, desenvolvimento de aplicações e segurança da informação.

A proposta consiste em criar um programa simples que solicite informações fictícias ao usuário e registre essas informações em um arquivo local.

O funcionamento pode ser dividido nas seguintes etapas:
1. Inicialização do programa Python.
2. Solicitação de uma informação fictícia ao usuário.
3. Apresentação de um aviso explicando a finalidade da coleta.
4. Confirmação do usuário para permitir o registro.
5. Armazenamento das informações em um arquivo local.
6. Possibilidade de visualizar e excluir os dados registrados.
Essa simulação permite compreender como programas podem coletar informações e por que a transparência e o consentimento são importantes.

É importante destacar que o projeto não deve realizar captura oculta de teclas, coleta de senhas reais, execução em segundo plano ou transmissão de informações para servidores externos.
2.4. Principais riscos identificados
A captura indevida de informações pode provocar diferentes consequências:
- Roubo de credenciais de acesso.
- Invasão de contas pessoais.
- Exposição de informações confidenciais.
- Fraudes financeiras.
- Comprometimento de dispositivos.
- Acesso indevido a sistemas corporativos.
2.5. Medidas de proteção
Para reduzir os riscos relacionados a malwares de captura de dados, algumas medidas são fundamentais:
- Utilizar antivírus e ferramentas de proteção atualizadas.
- Evitar baixar arquivos de fontes desconhecidas.
- Manter o sistema operacional atualizado.
- Não executar programas suspeitos.
- Utilizar autenticação multifator.
- Criar senhas fortes e diferentes para cada serviço.
- Monitorar atividades e processos desconhecidos no computador.
2.6. Resultados esperados
Com a realização do projeto, espera-se compreender como ocorre a coleta de informações por programas, identificar possíveis comportamentos maliciosos e reconhecer a importância das medidas de proteção.

Além disso, o desenvolvimento utilizando Python permite praticar conceitos de programação, manipulação de arquivos e interação com o usuário.
3. PROJETO 2 — GUARDAI: AGENTE INTELIGENTE PARA CIBERSEGURANÇA E ANÁLISE DE VULNERABILIDADES
3.1. Objetivo
O projeto GuardAI propõe o desenvolvimento de um agente inteligente voltado à cibersegurança, capaz de auxiliar na identificação, organização e análise de possíveis vulnerabilidades em sistemas computacionais.

A utilização de inteligência artificial nesse contexto busca facilitar a interpretação de informações técnicas, identificar possíveis riscos e apresentar recomendações para melhorar a segurança dos ambientes analisados.
3.2. Fundamentação teórica
Uma vulnerabilidade é uma falha ou fraqueza presente em um sistema, aplicação, rede ou configuração que pode ser explorada para comprometer sua segurança.

Essas vulnerabilidades podem surgir por diferentes motivos, como:
- Falhas no desenvolvimento de software.
- Sistemas desatualizados.
- Configurações inadequadas.
- Senhas fracas.
- Ausência de mecanismos de autenticação.
- Serviços desnecessariamente expostos.
A análise de vulnerabilidades é uma atividade importante dentro da segurança da informação, pois permite identificar problemas antes que sejam explorados por agentes maliciosos.

Com o avanço da inteligência artificial, surgiram novas possibilidades para automatizar parte desse processo, facilitando a interpretação de evidências e a classificação de riscos.
3.3. Funcionamento do GuardAI
O GuardAI pode ser desenvolvido como um assistente inteligente que recebe informações sobre determinado ambiente computacional e auxilia na identificação de possíveis problemas de segurança.

Seu funcionamento pode ser organizado em cinco etapas principais:

1. Coleta de informações

O sistema recebe informações sobre os ativos analisados, como sistemas operacionais, versões de softwares, configurações e registros de atividades.

2. Análise dos dados

As informações são processadas para identificar possíveis configurações inadequadas, componentes desatualizados e outros indicadores de risco.

3. Identificação de vulnerabilidades

O agente organiza os problemas encontrados e classifica os possíveis riscos de acordo com sua gravidade.

4. Recomendações de segurança

Com base nas evidências analisadas, o sistema apresenta recomendações para corrigir ou reduzir os riscos identificados.

5. Geração de relatórios

Por fim, o GuardAI organiza os resultados em um relatório contendo os problemas identificados, suas possíveis consequências e as medidas recomendadas.
3.4. Principais funcionalidades
Entre as funcionalidades que podem ser implementadas estão:
- Identificação de possíveis vulnerabilidades.
- Análise de configurações de segurança.
- Classificação de riscos.
- Interpretação de registros e informações técnicas.
- Recomendações para correção de falhas.
- Geração de relatórios automatizados.
- Organização de evidências de segurança.
3.5. Aplicação da inteligência artificial
A inteligência artificial pode contribuir significativamente para o funcionamento do GuardAI.

Por meio de modelos de linguagem e mecanismos de análise, o agente pode interpretar informações técnicas, explicar vulnerabilidades de maneira simplificada e sugerir medidas corretivas.

Por exemplo, ao identificar que determinado software está utilizando uma versão desatualizada, o agente pode explicar os riscos relacionados à situação e recomendar a atualização do componente.

Entretanto, as recomendações produzidas pela inteligência artificial precisam ser verificadas por um profissional, pois podem ocorrer interpretações incorretas ou informações imprecisas.
3.6. Importância do projeto
O GuardAI demonstra como a inteligência artificial pode ser utilizada como ferramenta de apoio à segurança da informação.

Sua aplicação pode contribuir para tornar os processos de análise mais organizados, reduzir o tempo necessário para interpretar informações e facilitar a identificação de possíveis problemas.

O projeto também permite explorar conhecimentos relacionados a programação, inteligência artificial, segurança de sistemas e análise de dados.
3.7. Resultados esperados
Espera-se desenvolver um protótipo capaz de receber informações técnicas, identificar possíveis problemas, organizar vulnerabilidades e apresentar recomendações de segurança.

Como resultado, o projeto poderá demonstrar a aplicação prática da inteligência artificial na área de cibersegurança.
4. PROJETO 3 — AUDITORIA DE ATAQUES DE FORÇA BRUTA UTILIZANDO KALI LINUX E MEDUSA
4.1. Objetivo
O objetivo deste projeto é compreender o funcionamento dos ataques de força bruta (Brute Force) e analisar como ferramentas especializadas podem ser utilizadas para avaliar a resistência dos mecanismos de autenticação.

Para isso, são utilizados o Kali Linux, sistema operacional amplamente empregado em testes de segurança, e a ferramenta Medusa, desenvolvida para auditoria de autenticação em serviços compatíveis.

O projeto também busca identificar vulnerabilidades relacionadas ao uso de senhas fracas e demonstrar mecanismos capazes de dificultar tentativas de acesso não autorizado.
4.2. Fundamentação teórica: ataque de força bruta
O ataque de força bruta é uma técnica utilizada para tentar descobrir credenciais de acesso por meio de diversas combinações de nomes de usuário e senhas.

O método consiste em realizar tentativas sucessivas até encontrar uma combinação válida ou atingir os limites estabelecidos pelo sistema.

Esse tipo de ataque pode ser direcionado a diferentes serviços que utilizam autenticação, dependendo das ferramentas e dos protocolos envolvidos.

A eficácia de um ataque de força bruta depende de diversos fatores:
- Complexidade da senha.
- Tamanho da senha.
- Quantidade de tentativas permitidas.
- Velocidade de resposta do serviço.
- Existência de bloqueios temporários.
- Presença de autenticação multifator.
Senhas curtas, previsíveis ou utilizadas em vários serviços aumentam significativamente os riscos de comprometimento de contas.
4.3. Kali Linux
it.wallpapers.com


O Kali Linux é uma distribuição Linux baseada em Debian, desenvolvida para atividades de segurança da informação e testes de penetração.

O sistema disponibiliza diversas ferramentas utilizadas por profissionais de segurança para analisar redes, sistemas, aplicações e mecanismos de autenticação.

Entre suas principais características estão:
- Ambiente voltado a testes de segurança.
- Disponibilidade de ferramentas de auditoria.
- Suporte a diferentes protocolos de rede.
- Possibilidade de execução em máquinas virtuais.
- Recursos para análise de vulnerabilidades.
Neste projeto, o Kali Linux será utilizado como ambiente de trabalho para a realização dos testes controlados.
4.4. Ferramenta Medusa
medium.com


A Medusa é uma ferramenta de linha de comando utilizada para testar mecanismos de autenticação em serviços compatíveis.

Ela permite avaliar combinações de usuários e senhas em ambientes de teste, auxiliando na identificação de problemas relacionados à resistência das credenciais.

Entre suas características estão:
- Suporte a diferentes módulos de autenticação.
- Utilização de listas de usuários e senhas.
- Execução de testes controlados.
- Identificação de respostas de autenticação.
- Possibilidade de auditoria em diferentes serviços compatíveis.
A ferramenta deve ser utilizada exclusivamente em sistemas próprios ou mediante autorização explícita.
4.5. Metodologia do projeto
O desenvolvimento do projeto será realizado em um laboratório virtual isolado, utilizando duas máquinas virtuais:
- Máquina de auditoria: Kali Linux, responsável pela execução das ferramentas.
- Máquina de teste: sistema configurado com um serviço de autenticação destinado ao laboratório.
A rede deverá ser configurada de maneira isolada, evitando que os testes atinjam dispositivos externos.

As etapas propostas são:

1. Preparação do ambiente

Instalação do Kali Linux em uma máquina virtual e configuração da rede de laboratório.

2. Configuração do alvo

Preparação de uma segunda máquina virtual com um serviço de autenticação destinado exclusivamente aos testes.

3. Preparação das credenciais

Criação de uma conta fictícia e de uma pequena lista de senhas de laboratório, sem utilizar credenciais reais ou listas obtidas de vazamentos.

4. Auditoria de autenticação

Utilização da Medusa para avaliar o comportamento do serviço diante de tentativas controladas de autenticação.

5. Análise dos registros

Verificação dos logs do sistema para identificar as tentativas realizadas, respostas do serviço e possíveis mecanismos de proteção acionados.

6. Aplicação de medidas preventivas

Configuração de mecanismos de proteção e comparação do comportamento do serviço antes e depois das alterações.
4.6. Exemplo de utilização da Medusa
A estrutura geral de um comando de auditoria local pode ser representada da seguinte maneira:
medusa -h 127.0.0.1 -u usuario_teste -P senhas-lab.txt -M MODULO_DO_SERVICO -n PORTA_DO_SERVICO


Nesse exemplo:
- medusa: executa a ferramenta.
- -h: identifica o endereço do ambiente de teste.
- 127.0.0.1: representa o próprio computador.
- -u: informa o usuário fictício.
- -P: indica o arquivo de senhas de laboratório.
- -M: seleciona o módulo correspondente ao serviço.
- -n: informa a porta utilizada pelo serviço.
Os marcadores do serviço e da porta devem ser ajustados de acordo com a configuração do laboratório e com a documentação da versão instalada.

O exemplo utiliza o endereço de loopback para manter a demonstração restrita ao próprio computador.
4.7. Riscos relacionados aos ataques de força bruta
Os ataques de força bruta podem provocar diferentes consequências quando mecanismos de proteção são insuficientes:
- Acesso não autorizado a contas.
- Comprometimento de informações pessoais.
- Invasão de sistemas corporativos.
- Exposição de dados confidenciais.
- Utilização indevida de serviços.
- Comprometimento de ambientes de rede.
Além disso, tentativas repetidas de autenticação podem gerar sobrecarga em determinados serviços, prejudicando sua disponibilidade.
4.8. Medidas de proteção contra ataques de força bruta
Existem diferentes mecanismos que podem ser utilizados para reduzir a eficácia desses ataques:

Senhas fortes: utilização de senhas longas, únicas e difíceis de adivinhar.

Autenticação multifator (MFA): adição de uma segunda etapa de verificação para dificultar acessos indevidos.

Bloqueio temporário: limitação ou bloqueio de novas tentativas após determinado número de falhas.

Rate Limiting: controle da quantidade de solicitações de autenticação permitidas em determinado período.

Monitoramento de logs: análise de registros para identificar padrões suspeitos de autenticação.

Restrição de acesso: limitação dos serviços administrativos a redes e dispositivos autorizados.
4.9. Resultados esperados
Com a realização do projeto, espera-se compreender o funcionamento dos ataques de força bruta, conhecer a utilização de ferramentas de auditoria e identificar as principais fragilidades relacionadas aos mecanismos de autenticação.

Também se espera demonstrar como medidas preventivas podem reduzir a possibilidade de acesso não autorizado.

O projeto permite desenvolver conhecimentos práticos sobre Linux, redes de computadores, protocolos de autenticação, segurança de sistemas e análise de registros.
5. COMPARAÇÃO ENTRE OS PROJETOS
Os três projetos apresentam abordagens diferentes, mas complementares dentro da área de cibersegurança.
Projeto	Principal conhecimento
Simulação de malware em Python	Programação, coleta de dados e proteção de informações
GuardAI	Inteligência artificial e análise de vulnerabilidades
Kali Linux e Medusa	Linux, redes e auditoria de autenticação
A simulação em Python permite compreender como informações podem ser coletadas por programas. O GuardAI apresenta uma aplicação de inteligência artificial voltada à identificação e análise de riscos. Já o projeto com Kali Linux e Medusa demonstra como mecanismos de autenticação podem ser avaliados e protegidos.

Em conjunto, os projetos permitem desenvolver uma visão mais abrangente sobre ameaças digitais e mecanismos de defesa.
6. CONHECIMENTOS E TECNOLOGIAS ENVOLVIDAS
Durante o desenvolvimento dos projetos, diferentes tecnologias e conceitos de computação podem ser explorados.
Tecnologia/conceito	Aplicação
Python	Desenvolvimento da simulação de coleta de dados
Linux	Administração e utilização do ambiente Kali
Kali Linux	Ambiente de testes de segurança
Medusa	Auditoria de mecanismos de autenticação
Redes de computadores	Comunicação entre máquinas virtuais
Inteligência artificial	Análise e interpretação de vulnerabilidades
Segurança da informação	Identificação e prevenção de ameaças
Logs	Monitoramento e análise de eventos
Esses conhecimentos são importantes para a formação de profissionais que desejam atuar em áreas como segurança ofensiva, segurança defensiva, análise de vulnerabilidades, desenvolvimento seguro e testes de penetração.
7. CONSIDERAÇÕES ÉTICAS E LEGAIS
A utilização de ferramentas de cibersegurança exige responsabilidade, conhecimento técnico e respeito aos limites legais.

Ferramentas como Kali Linux e Medusa podem ser utilizadas tanto para atividades legítimas de auditoria quanto para tentativas de acesso não autorizado.

Por esse motivo, todos os testes devem ser realizados em ambientes próprios, laboratórios virtuais ou sistemas para os quais exista autorização explícita.

No Brasil, o acesso não autorizado a dispositivos e sistemas pode configurar infração penal, conforme as circunstâncias e a legislação aplicável.

Também é importante preservar informações pessoais, evitar a exposição de credenciais e não utilizar dados reais durante atividades acadêmicas.

A finalidade desses projetos é exclusivamente educacional, buscando compreender vulnerabilidades e desenvolver conhecimentos voltados à proteção de sistemas e informações.
8. CONCLUSÃO
O desenvolvimento dos três projetos apresentados permite compreender diferentes aspectos da cibersegurança, desde o funcionamento de programas capazes de coletar informações até a utilização de inteligência artificial para análise de vulnerabilidades e ferramentas especializadas para auditoria de autenticação.

O primeiro projeto demonstra a importância de compreender como informações podem ser coletadas por programas e quais riscos estão associados à exposição de dados pessoais.

O segundo apresenta o potencial da inteligência artificial como ferramenta de apoio à segurança da informação, permitindo organizar evidências, identificar possíveis vulnerabilidades e recomendar medidas corretivas.

O terceiro projeto proporciona uma experiência prática com Kali Linux e Medusa, possibilitando estudar os ataques de força bruta, compreender as fragilidades de mecanismos de autenticação e avaliar a importância de medidas preventivas.

Conclui-se que a combinação desses conhecimentos contribui para a formação técnica na área de cibersegurança, proporcionando contato com programação, sistemas operacionais, redes, inteligência artificial e auditoria de segurança.

Mais do que conhecer ferramentas utilizadas em ataques, é fundamental compreender como elas funcionam, quais riscos representam e como desenvolver mecanismos capazes de proteger sistemas e informações.
9. REFERÊNCIAS BIBLIOGRÁFICAS
- PYTHON SOFTWARE FOUNDATION. Python Documentation. Disponível em: https://docs.python.org/3/
- KALI LINUX. Official Documentation. Disponível em: https://www.kali.org/docs/
- MEDUSA. Medusa Network Login Auditor. Disponível em: https://github.com/jmk-foofus/medusa
- OWASP FOUNDATION. OWASP Top 10. Disponível em: https://owasp.org/www-project-top-ten/
- OWASP FOUNDATION. Authentication Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- NIST. Cybersecurity Framework. Disponível em: https://www.nist.gov/cyberframework
