
## Problemas ao Iniciar o JBoss

Vá até a pasta onde o JBoss esta instalado e delete todos os arquivos existentes em `jboss-eap-X.X/standalone/deployments`.  
Agora publique novamente o projeto e inicie o servidor para testeas.

## Problemas com exibição de imagens na Zul utilizando <imagebind>

Abra o arquivo XML de configuração do ZK, disponível no caminho `/suaaplicacao-frontend/src/main/webapp/WEB-INF/zk.xml`.  
Sete a configuração `disable-event-thread` para false.

```xml
...
<disable-event-thread>false</disable-event-thread>
...
```