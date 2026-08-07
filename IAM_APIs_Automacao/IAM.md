# Identity and Access Management (IAM)

## Visão Geral de Agencies

Uma Agency é um recurso do IAM que permite delegar permissões de uma conta Huawei Cloud para outras entidades, como serviços, outras contas ou um Identity Provider (IdP) de terceiros. 

Quando o IAM é integrado a um IdP de terceiros para permitir o SSO (Single Sign-On), o usuário realiza a autenticação no IdP e, após o login, recebe as permissões definidas pela Agency associada à integração. Dessa forma, o usuário consegue acessar e operar recursos da Huawei Cloud usando as permissões delegadas por essa Agency, sem a necessidade de possuir diretamente um usuário IAM na conta. 

Como as Agencies são mecanismos de autorização, elas não possuem credenciais estáticas próprias. Ou seja, uma Agency não possui uma AK/SK (Access Key/Secret Key) associada diretamente a ela.

As permissões de uma Agency são definidas por meio das policies associadas à própria Agency. Dessa forma, quando uma operação é realizada na Huawei Cloud utilizando uma Agency, o IAM verifica quais policies estão vinculadas a essa Agency para determinar quais ações o solicitante está autorizado a executar e quais recursos ele pode acessar.

Em resumo, a **Agency representa a identidade à qual as permissões são delegadas**, enquanto **as policies determinam exatamente o que essa identidade pode fazer na Huawei Cloud**. As credenciais utilizadas para realizar a autenticação pertencem à entidade que está assumindo ou utilizando a Agency, e não à Agency em si.

## Delegação de Acesso Entre Contas

Uma das principais finalidades das Agencies é permitir a delegação de acesso entre diferentes contas Huawei Cloud, sem a necessidade de compartilhar credenciais entre elas.

Por exemplo, suponha que existam duas contas:

* Conta A: possui os recursos que precisam ser acessados.
* Conta B: possui os usuários que precisam operar esses recursos.

Nesse cenário, a Conta A pode criar uma Agency e conceder a ela as permissões necessárias para acessar e operar seus recursos. Essa Agency pode ser disponibilizada para a Conta B, permitindo que seus usuários assumam a Agency.

O fluxo funciona da seguinte forma:

1. Um administrador da Conta A cria uma Agency e define, por meio de policies, quais recursos e ações poderão ser acessados.
2. A Agency é configurada para permitir que a Conta B a assuma.
3. Um usuário que tenha acesso à Conta B realiza seu login normalmente nessa conta.
4. A partir da Conta B, o usuário utiliza a opção Switch Role para assumir a Agency da Conta A.
5. Após assumir a Agency, o usuário passa a operar os recursos da Conta A de acordo com as permissões definidas nas policies da Agency.

Dessa forma, o usuário não precisa fazer login diretamente na Conta A. Ele continua autenticado na Conta B, mas assume temporariamente uma identidade com permissões delegadas pela Conta A e, assim, consegue operar os recursos dessa conta.

Em resumo:

Usuário → Login na Conta B → Switch Role → Agency da Conta A → Permissões definidas pelas Policies → Recursos da Conta A
