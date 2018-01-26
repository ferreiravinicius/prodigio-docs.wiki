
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

## Erro "Builders Order Problem"

![Problema com Ordem de Build](./imagens/troubleshooting/x-builders-order.png)

Na view `Markers` do Eclipse, pressione com o botão direito no erro, clique em `Quick Fix` ou atalho `Ctrl + 1`, seleciona `Change Order of Builders` e pressione `Finish`.
 