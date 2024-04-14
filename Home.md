## Allure TestOps  

1. Создаем проект с репозиторием и размечаем тесты  
2. Создаем сборку в Дженкинсе на основе созданного проекта  
Параметр True позволяет не падать сброрке даже если какой то из тестов упал. В примере так специально к тесты настроены так чтобы падать рандомно
	`pytest --alluredir=./allure-result . || true `

3. Создаем пустой проект в `AllureTestOps`  
4. В сборке Jenkins в разделе Послесборочные операции отключаем Аллюр репорт галочкой `Disable`  
5. `Bilds environments` - ставим галочку `Allure uploads result`  
6. `Server` - `allure-server`  
7. Связать свой проект с `Allure testops`  c сборкой в `jenkins`:  
	`settings-access- +outside coloborration - add jenkins agent - permission - wrute`
8. Выбираеам свой проект в Jenkins как он называется на `AlluretestOps` в разделе `project`  
9. добавляем раздел `Results` и там указываем название папки `allure-results`  

Добавление доп меток которые мы прописали в коде и теперь хотим добавить в наш отчет Те в коде уже все есть
1 В аллюр тест опс - settings - environment 
- добавим наши из дженкинс ENDPOINT - Host
и BROWSER - browser

2 Custom Fields - добавим наш признак из кода msrv - microservice

3 Test Layers - web - UI tests
rest - API tests


После запуска в Дженкинс и формирования отчета в Аллюртестопс чтобы появилисьб в разделе тест кейсы надо остановить запуск в соответсвующем разделе и потом перейти в вкладку testcases

Можно сделать еще одно дерево тестов:
settings - trees -  и например добавить microservices - path microservices

Блок 3 - Ручные тесты

1 Разблокируем древо тестов на вкладке Тест кейсы
2 Добавляем ручной тест и расписываем шаги
3 Добавляем ему Тэги (правое меню)
