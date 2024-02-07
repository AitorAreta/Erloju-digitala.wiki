Sarrera

Azken erronka bezala hainbat proiektu ezberdin burutu zitzaigun, baina azkenik erloju digital bat egitea erabaki genuen. Erloju honek ordua eta tenperatura denbora errealean adieraziko digu.

Desplazamendurako LED matrize-pantaila baterako softwarea erabiliko dugu, ESP32 erabiliz Internetera konektatzeko. Proiektu honetan erabilitako espezifikoak kolore gorrikoak dira, eta 32 LEDeko zabalera eta 8 LEDeko altuera dute. 8x8ko lau LED modulu daude plaka horietan muntatuta, bakoitzak LED MAX7219 kontrolagailu bat du eta elkarren artean elkartutak daude.  

Azkenik, erlojua eta tenperatura denbora errealean aipatuko diguna bi sensore izango dira. Lehenengoa, DS3231 denbora errealeko erloju-modulua (RTC) modulu elektroniko bat da ordua ESP32etik hartuko duena internet bidez. Bigarrena, BME280 temperatura eta hezetasuneko sentsorea da.

Esteka honetan oinarritu gara proiektua egiteko https://www.instructables.com/A-Scrolling-Digital-Clock-and-Weather-Station/