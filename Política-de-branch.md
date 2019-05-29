# Política de _Branching_

A política de _branching_ adotada neste projeto é o já bem conceituado GitFlow, criado por Vincent Driessen. 
Esta escolha foi feita tendo em vista as principais necessidades para este projeto, que são bem atendidas por este modelo de _branching_, como desenvolvimento paralelo de Features (Issues), Versões bem definidas do projeto (Sprints) e a capacidade de identificar e corrigir bugs rapidamente para próximas versões do projeto.

## GitFlow  

Neste projeto adotaremos a divisão padrão de _branching_ recomendada para o uso do GitFlow, isto é, vamos utilizar 5 tipos de _branches_ ao longo do projeto:


* ### **Branch master** 
 Será a _branch_ que contém o código em nível de produção, ou seja, o código da Sprint mais recente existente no projeto. Todo o código novo produzido eventualmente será juntado com esta.

* ### **Branch develop_**
 É a _branch_ que contém código em nível preparatório para a próxima entrega de Sprint. Ou seja, quando features são terminadas, elas são juntadas a esta _branch_, testadas, e somente depois a versão mais recente desta é adicionada a uma nova _branch_ release para então serem juntadas com a _branch_ master, como explicado abaixo. Além disso, esta é a _branch_ principal de onde todos os pulls serão realizados. Nomeada seguindo o padrão: `develop_semestre-ano` (e.g. `develop_1-2019`).

* ### **Branches feature/**
 São _branches_ nas quais serão desenvolvidos e implementados novos recursos (Stories/Issues). Essas _branches_ têm o nome começando com feature/* (exemplo: feature/login) e são criadas a partir da _branch_ develop. Ao término do desenvolvimento da feature em questão, esta _branch_ será mesclada com a develop e em seguida apagada. 

* ### **Branches hotfix/**
 São _branches_ nas quais são realizadas correções de bugs críticos encontrados no código em nível de produção, e que por isso são criadas a partir da _branch_ master, e após correções são juntadas diretamente com a _branch_ master, para que a versão atual seja corrigida, e com a _branch_ develop, para que essa correção persista para as próximas versões. Essas _branches_ têm o nome começando com hotfix/ e terminando com o próximo sub-número de versão (exemplo: hotfix/2.31.1); Vide nomenclatura de versionamento, abaixo.

* ### **Branches release/**
 São _branches_ com um nível de confiança maior do que a _branch_ develop e a última chance de identificar e corrigir algum bug antes de nível de produção. Estas se encontram em nível de preparação para ser juntada com a _branch_ master e com a _branch_ develop (para caso tenha ocorrido alguma correção de bug na branch release/* em questão). Essas _branches_ têm o nome começando com release/ e terminando com o número da próxima versão do software (seguindo o exemplo do hotfix, dado acima, seria algo como release/2.32.0).


***


### **Nomenclatura de versionamento**
"Versão X.Y.Z", onde X,Y e Z são números positivos representando, respectivamente: Projeto, Sprint, Bugfix. Ou seja, esta primeira versão do monitoriaCIC, sprint 5, correção do segundo bug achado ficaria: "Versão 1.5.2"


***


## Workchart

![Git-Flow-Workchart](https://jeffkreeftmeijer.com/git-flow/git-flow.png)