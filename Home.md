###**Instruções**
***

Este script foi aplicado no sistema operacional: _Ubuntu 14.04 lts._

1. Será necessário atualizar a sua distribuição do Ubuntu, para isso execute os seguintes comandos:  
`sudo apt-get update`  
`sudo apt-get dist-upgrade`  
  
2. Instale o dos2unix:  
`sudo apt-get install dos2unix -y`  
  
3. Realize o download do Script em qualquer pasta, aconselho criar uma pasta.  
`sudo mkdir /opt/script`  
`cd /opt/script`  
`sudo wget https://raw.github.com/gabrielbr17/Others/master/odooInstall.sh`  
  
4. Execute o dos2unix no script:  
`sudo dos2unix odooInstall.sh`  
  
5. Conceda permissões de execução para o script:  
`sudo chmod -X odooInstall.sh`  
`sudo chmod 777 odooInstall.sh`

6. Execute o script:  
`sudo ./odooInstall.sh`  

7. Crie um usuário odoo para o postgres:  
`sudo su - postgres`  
`createuser --createdb --username postgres --no-createrole --no-superuser --pwprompt odoo`  
_Senha digite odoo._  
`exit`
  
8. Instale o serviço, para que inicie automaticamente quando o computador for ligado:  
`sudo update-rc.d odoo-server defaults`  
    
9. Reinicie o sistema:  
`sudo reboot`  
  
10. Pronto para seguir prosseguir com a instalação dos modulos siga este [tutorial](https://github.com/OCA/l10n-brazil/wiki/Instala%C3%A7%C3%A3o-Odoo-v8-em-Ubuntu-Server-14.04-LTS), lembrando de instalando um modulo por vez.  
  
O Script foi feito com base no tutorial disponibilizado pelo pessoal da OCA, Link da Wiki deles:  
[https://github.com/OCA/l10n-brazil/wiki/Instala%C3%A7%C3%A3o-Odoo-v8-em-Ubuntu-Server-14.04-LTS](https://github.com/OCA/l10n-brazil/wiki/Instala%C3%A7%C3%A3o-Odoo-v8-em-Ubuntu-Server-14.04-LTS)  

















