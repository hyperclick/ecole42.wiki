#   минорный и мажорный номер устройства? (ls -l /dev)
9 replies

lmonkfis  3 days ago
Привет!) Делаю тоже, ft_ls. Для чего нам эти данные нужны, не подскажешь?

mbrella  3 days ago
Через макросы minor major

mbrella  3 days ago
Нужны они для b и c файлов вроде

mbrella  3 days ago
Вместо размера

lmonkfis  3 days ago
Понял, спасибо

sleonard:clion:  3 days ago
@mbrella а где эти макросы определены? я нашел только вот такое на стек оверфлоу, но они неправильно работают и у нас нет kdev_t.h где они по идее должны быть (edited) 
Untitled 
#define MINORBITS        20
#define MINORMASK        ((1U << MINORBITS) - 1)
​
#define MAJOR(dev)        ((unsigned int) ((dev) >> MINORBITS))
#define MINOR(dev)        ((unsigned int) ((dev) & MINORMASK))




sleonard:clion:  3 days ago
нашел (edited) 

hgranule:visio:  3 days ago
sys/types.h ?

hgranule:visio:  3 days ago
Попробуй чекнуть через man major/minor