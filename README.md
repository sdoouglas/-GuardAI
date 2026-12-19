# -GuardAI
GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

GuardAI - Assistente de segurança digital
Projeto feito em parceria com a DIO e utilizando o DIO Agent e rodando o Hermes.
O projeto GuardI.AI é uma versão adaptada do DIO Agent para auxiliar como mentor de segurança digital e proteção de sistemas.
Utilizando o VSCODE tive a oportunidade de aprender python, melhorar meu conhecimento em github, conhecer a segurança da informação com outra visão.
A ideia inicial do projeto é criar uma inteligência artificial para ajudar quem está aprendendo a entender as falhas em sites e sistemas avaliando risco e descobrir como proteger os dados.

Alcance do projeto
Criar um assistente focado em segurança digital
Montar um passo a passo próprio para investigar falhas.
Reunir conceitos básicos de proteção para o assistente consultar.
Ensinar como evitar problemas na prática
Testar falhas e correções em ambientes de estudo.

O que foi utilizado no projeto
Hermes: o assistente que roda a base
DIO Agent: Base inicial do projeto
Python e SQLite: usados para exemplificar e utilizar para base prática de user e password.
PoweShell: instalar e rodar os programas no Windows.
MITR ATT&CK: Guia de referência para entender tipos de ataques.
Git e GitHub: Para salvar e postar o trabalho para a plataforma.

Ajustes do Assistente
Analisei e criei guia (skills/vulnerability-analysis/SKILL.md)para o assistente investigar falhas em ordem, entender o cenário, achar o problema e explicar os riscos, guia e diagnostico e sugerir correções e checar todo o conceito utilizando um ambiente autorizado e sistema sendo feito em local seguro para que a rede não seja exposta.
Base de consulta: foi montado o (agent/knowledge/security-basics.md) com base em falhas, ameaças, riscos, privacidade, integridade e disponibilidade.

Perfil de resposta: foi ajustado o perfil (agent/knowledge/security-basics.md) para interagir e ser um “professor” e puxar o raciocínio de quem está perguntando, em vez de só sair jogando as respostas no terminal.

Regras: foi atualizado o AGENTS.md para ele usar o guia, consultar a base e manter uma resposta a postura de se entender e auxiliar.

Teste feito no laboratório
Falhas de Login/banco de dados, foi analisado em python com SQLite para ver e juntar direto o comando pode abrir e fechar a invasão.
Correção no código: foi alterado o jeito de montar a consulta para separar os dados no comando, reduzindo o risco e falhas um dos motivos de refazer foi pois o hermes orientou que tinha vazamento de dados no login e senha do banco de dados.

Teste práticos em ambiente controlado: foi criado um servidor Linux, kali Linux um server com Windows 10 e máquinas virtuais com virtual box, para proteção de dados e da rede local.

Testes de funcionamento:
Depois de configurar o ambiente, foi testado no hermes e ele chegou a ter dificuldade de achar o guia de análise no começo, mas com ajustes em powerShell conseguiu fazer todo o caminho solicitado no comando.
Esperava que o ambiente estivesse mais seguro, mas percebemos que apesar de termos cuidado existe muitas portas para se abrir para invasores.

Conclusão:
Com o curso apresentado pela DIO juntamente com o Santander percebemos em toda a trilha eles nos orienta a ser a melhor pessoa possível para iniciar a área de cibersegurança, nos orienta a documentar, a ter autorização e tudo mais pois qualquer abertura de caminho sem o consentimento da outra parte gera crime.
Ser profissional de segurança da informação não é uma tarefa fácil, mas com os cursos nos deixa capacitado a ter uma melhor orientação de onde ir para onde ir, com tudo o que foi apresentado em aulas e desafios, tarefas e provas tive a honra de aprender muito e ainda me apaixonar ainda mais pela área que está crescendo e precisando de muitos profissionais capacitados.
Hoje tenho o conhecimento de suporte de TI e me ajudou bastante e me ensinou muito em algumas coisas que não lembrava ou ainda não sabia  e o que me surpreendeu foi em redes pois é uma área que não tinha tanto conhecimento mas estou saindo com uma baita bagagem.

