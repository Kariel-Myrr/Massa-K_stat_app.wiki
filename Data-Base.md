Пока существует только одна таблица: WeightData

Ее колонки:

* id
* date
* shipper
 reference
* contid
* tare
* sealid
* location
* operator
* notes

Функции:
* onUbgrade - как я понял занести изменения в файл
* addMeasurement - на вход даете ContentValues(это как массив пар: колонка а БД + то, что туда записать)
* updateData - id взвешивания, кот нужно отредачить + на вход стринги под каждую колонку. Редачит взвешивание
* deleteData - удаляет взвешивание под нужным id
* getAllData\getData - в теории дает дату, но как ее обработать хз

