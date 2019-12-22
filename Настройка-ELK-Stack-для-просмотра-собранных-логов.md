# Настройка ELK Stack для просмотра собранных логов
Для просмотра нам понадобятся 3 программы: Elasticsearch, Kibana и Filebeat

## Установка Elasticsearch
* Скачиваем архив с Elasticsearch
https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.5.1-windows-x86_64.zip
* Распаковываем его
* Заходим в папку elasticsearch-7.5.1 через Powershell и прописываем следующую команду:
`.\bin\elasticsearch-service.bat install`

## Установка Filebeat
* Скачиваем архив с Filebeat
https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.5.1-windows-x86_64.zip
* Распаковываем его
* Открываем файл filebeat-7.5.1/filebeat.yml и копируем содержимое, например, [отсюда](https://github.com/MukkuMayc/AM-CP-Log-Analyzer/blob/master/config/filebeat.yml), заменяя paths в разделе filebeat.inputs с c:\forwarded-logs2019_*\* на путь, по которому лежат ваши логи
* Заходим в папку filebeat-7.5.1 через Powershell и прописываем `.\install-service-filebeat.ps1`

## Установка Kibana
* Скачиваем архив с Kibana
https://artifacts.elastic.co/downloads/kibana/kibana-7.5.1-windows-x86_64.zip
* Распаковываем его
* Заходим в папку kibana-7.5.1 через Powershell и прописываем следующую команду:
`.\bin\kibana.bat`

Теперь мы можем перейти по адресу localhost:5601 и увидеть открывшуюся перед нами Кибану. Но перед тем, как увидеть сами логи, необходимо сделать следующее:
* В левой панели перейти в Management -> Index patterns -> Create index pattern
* В поле Index pattern пишем filebeat-*, нажимаем Next step
* В поле Time Filter field name Refresh выбираем @timestamp, нажимаем Create index pattern
* В левой панели переходим в Discover, теперь там должны появиться логи