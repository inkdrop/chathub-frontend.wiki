# Storybook
O Storybook é uma ferramenta usada para desenvolver componentes de uma forma isolada e
independente da aplicação utilizando ```stories```. Um componente pode ter várias ```stories```
e cada uma delas deve representar um estado diferente do mesmo componente. Por exemplo:

![Estado 1](http://i.imgur.com/uvJlF94.png "Estado 1")

![Estado 2](http://i.imgur.com/lrWGcIH.png "Estado 2")

## Como usar
- Crie um novo componente no dir ```components``` (ex ```Button.js```)
- Crie uma ```story``` para esse componente (mesmo nome, mas com letra minúscula, ex ```button.js```)
no dir ```stories``` que fica dentro de ```components```
- Declare essa nova ```story``` na configuração do ```Storybook``` em ```.storybook/config.js```
- Para rodar o Storybook execute ```$ npm run storybook```
- Agora é só fritar codando seus componentes enquanto o Storybook atualiza tudo automaticamente p vc.