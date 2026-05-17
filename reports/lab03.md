## Laboratory work III(Homework)

\## Laboratory work III(Homework)

Данная лабораторная работа посвещена изучению систем автоматизации сборки проекта на примере CMake

(Вводные данные "$"

Выходные данные "--"

Вводные данные в cat ">")



$ git clone https://github.com/tp-labs/lab03.git

\-- Клонирование в «lab03»...

remote: Enumerating objects: 91, done.

remote: Counting objects: 100% (30/30), done.

remote: Compressing objects: 100% (9/9), done.

remote: Total 91 (delta 23), reused 21 (delta 21), pack-reused 61 (from 1)

Получение объектов: 100% (91/91), 1.02 МиБ | 110.00 КиБ/с, готово.

Определение изменений: 100% (41/41), готово.

$ cd lab03

(Перемещаем папку lab03 из reports в projects)

$ nano CMakeLists.txt (в папке formatter\_lib)

$ cmake\_minimum\_required(VERSION 3.4)

project(formatter)

set(CMAKE\_CXX\_STANDARD 11)

set(CMAKE\_CXX\_STANDARD\_REQUIRED ON)

add\_library(formatter STATIC formatter.cpp)

include\_directories(${CMAKE\_CURRENT\_SOURCE\_DIR})

$ mkdir build \&\& cd build

$ cmake ..

\-- CMake Deprecation Warning at CMakeLists.txt:1 (cmake\_minimum\_required):

Compatibility with CMake < 3.10 will be removed from a future version of

CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- The C compiler identification is GNU 14.2.0

\-- The CXX compiler identification is GNU 14.2.0

\-- Detecting C compiler ABI info

\-- Detecting C compiler ABI info - done

\-- Check for working C compiler: /usr/bin/cc - skipped

\-- Detecting C compile features

\-- Detecting C compile features - done

\-- Detecting CXX compiler ABI info

\-- Detecting CXX compiler ABI info - done

\-- Check for working CXX compiler: /usr/bin/c++ - skipped

\-- Detecting CXX compile features

\-- Detecting CXX compile features - done

\-- Configuring done (0.3s)

\-- Generating done (0.0s)

\-- Build files have been written to: /home/egor/EgorMezin/workspace/projects/lab03/lab03/formatter\_lib/build

$ cmake --build .

\-- \[ 50%] Building CXX object CMakeFiles/formatter.dir/formatter.cpp.o

\[100%] Linking CXX static library libformatter.a

\[100%] Built target formatter

2.(Переходим в formatter\_ex\_lib)

$ nano CMakeLists.txt

$ cmake\_minimum\_required(VERSION 3.4)

project(formatter\_ex)

set(CMAKE\_CXX\_STANDARD 11)

set(CMAKE\_CXX\_STANDARD\_REQUIRED ON)

\# Путь к библиотеке formatter

set(FORMATTER\_LIB\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_lib)

\# Добавляем поддиректорию с formatter

add\_subdirectory(${FORMATTER\_LIB\_PATH} ${CMAKE\_BINARY\_DIR}/formatter\_lib)

\# Создаем библиотеку formatter\_ex

add\_library(formatter\_ex STATIC

${CMAKE\_CURRENT\_SOURCE\_DIR}/formatter\_ex.cpp

)

\# Добавляем пути для поиска заголовочных файлов

target\_include\_directories(formatter\_ex PRIVATE

${CMAKE\_CURRENT\_SOURCE\_DIR}

${FORMATTER\_LIB\_PATH}

)

\# Линкуем с библиотекой formatter

target\_link\_libraries(formatter\_ex formatter)

$ mkdir build \&\& cd build

$ cmake ..

\-- CMake Deprecation Warning at CMakeLists.txt:1 (cmake\_minimum\_required):

Compatibility with CMake < 3.10 will be removed from a future version of

CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- The C compiler identification is GNU 14.2.0

\-- The CXX compiler identification is GNU 14.2.0

\-- Detecting C compiler ABI info

\-- Detecting C compiler ABI info - done

\-- Check for working C compiler: /usr/bin/cc - skipped

\-- Detecting C compile features

\-- Detecting C compile features - done

\-- Detecting CXX compiler ABI info

\-- Detecting CXX compiler ABI info - done

\-- Check for working CXX compiler: /usr/bin/c++ - skipped

\-- Detecting CXX compile features

\-- Detecting CXX compile features - done

CMake Deprecation Warning at /home/egor/EgorMezin/workspace/projects/lab03/lab03/formatter\_lib/CMakeLists.txt:1 (cmake\_minimum\_required):

Compatibility with CMake < 3.10 will be removed from a future version of

CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- Configuring done (0.3s)

\-- Generating done (0.0s)

\-- Build files have been written to: /home/egor/EgorMezin/workspace/projects/lab03/lab03/formatter\_ex\_lib/build

$ cmake --build .

\-- \[ 25%] Building CXX object formatter\_lib/CMakeFiles/formatter.dir/formatter.cpp.o

\[ 50%] Linking CXX static library libformatter.a

\[ 50%] Built target formatter

\[ 75%] Building CXX object CMakeFiles/formatter\_ex.dir/formatter\_ex.cpp.o

\[100%] Linking CXX static library libformatter\_ex.a

\[100%] Built target formatter\_ex



(Создаём папку hello\_world и переходим в неё)

$ nano CMakeLists.txt

$ cmake\_minimum\_required(VERSION 3.4)

project(hello\_world)

set(CMAKE\_CXX\_STANDARD 11)

set(CMAKE\_CXX\_STANDARD\_REQUIRED ON)

set(FORMATTER\_EX\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_ex\_lib)

set(FORMATTER\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_lib)

add\_executable(hello\_world hello\_world.cpp)

target\_include\_directories(hello\_world

PRIVATE

/home/egor/EgorMezin/workspace/projects/lab03/lab03/formatter\_ex\_lib

)

target\_link\_libraries(hello\_world

${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_ex\_lib/build/libformatter\_ex.a

${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_lib/build/libformatter.a

)

$ nano hello\_world.cpp

$ #include "formatter\_ex.h"

\#include <iostream>

int main() {

formatter(std::cout, "Hello, World!") << std::endl;

return 0;

}

$ mkdir build

$ cd build

$ cmake ..

\-- CMake Deprecation Warning at CMakeLists.txt:1 (cmake\_minimum\_required):

Compatibility with CMake < 3.10 will be removed from a future version of

CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- The C compiler identification is GNU 14.2.0

\-- The CXX compiler identification is GNU 14.2.0

\-- Detecting C compiler ABI info

\-- Detecting C compiler ABI info - done

\-- Check for working C compiler: /usr/bin/cc - skipped

\-- Detecting C compile features

\-- Detecting C compile features - done

\-- Detecting CXX compiler ABI info

\-- Detecting CXX compiler ABI info - done

\-- Check for working CXX compiler: /usr/bin/c++ - skipped

\-- Detecting CXX compile features

\-- Detecting CXX compile features - done

\-- Configuring done (0.3s)

\-- Generating done (0.0s)

\-- Build files have been written to: /home/egor/EgorMezin/workspace/projects/lab03/lab03/hello\_world/build

$ cmake --build .

\-- \[ 50%] Building CXX object CMakeFiles/hello\_world.dir/hello\_world.cpp.o

\[100%] Linking CXX executable hello\_world

\[100%] Built target hello\_world

$ chmod +x hello\_world.cpp

(проверка работы)

$ ./hello\_world

\---

Hello, World!



(переходим в папку solver\_lib)

$ nano CMakeLists.txt

$ cmake\_minimum\_required(VERSION 3.4)

project(solver\_lib)

set(CMAKE\_CXX\_STANDARD 11)

set(CMAKE\_CXX\_STANDARD\_REQUIRED ON)

add\_library(solver\_lib STATIC ${CMAKE\_CURRENT\_SOURCE\_DIR}/solver.cpp)

target\_include\_directories(solver\_lib PUBLIC ${CMAKE\_CURRENT\_SOURCE\_DIR})

\# Принудительно включаем cmath перед компиляцией

target\_compile\_options(solver\_lib PRIVATE -include cmath)

$ mkdir build

$ cd build

$ cmake ..

\-- CMake Deprecation Warning at CMakeLists.txt:1 (cmake\_minimum\_required):

Compatibility with CMake < 3.10 will be removed from a future version of

CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- The C compiler identification is GNU 14.2.0

\-- The CXX compiler identification is GNU 14.2.0

\-- Detecting C compiler ABI info

\-- Detecting C compiler ABI info - done

\-- Check for working C compiler: /usr/bin/cc - skipped

\-- Detecting C compile features

\-- Detecting C compile features - done

\-- Detecting CXX compiler ABI info

\-- Detecting CXX compiler ABI info - done

\-- Check for working CXX compiler: /usr/bin/c++ - skipped

\-- Detecting CXX compile features

\-- Detecting CXX compile features - done

\-- Configuring done (0.3s)

\-- Generating done (0.0s)

\-- Build files have been written to: /home/egor/EgorMezin/workspace/projects/lab03/lab03/solver\_lib/build

$ cmake --build .

\-- \[ 50%] Building CXX object CMakeFiles/solver\_lib.dir/solver.cpp.o

\[100%] Linking CXX static library libsolver\_lib.a

\[100%] Built target solver\_lib

(Переходим в папку solver\_application)

$ nano CMakeLists.txt

$ cmake\_minimum\_required(VERSION 3.4)

project(solver\_application)

set(CMAKE\_CXX\_STANDARD 11)

set(CMAKE\_CXX\_STANDARD\_REQUIRED ON)

add\_executable(solver\_application equation.cpp)

target\_include\_directories(solver\_application PRIVATE

${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_lib

${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_ex\_lib

${CMAKE\_CURRENT\_SOURCE\_DIR}/../solver\_lib

)

target\_link\_libraries(solver\_application

${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_ex\_lib/build/libformatter\_ex.a

${CMAKE\_CURRENT\_SOURCE\_DIR}/../solver\_lib/build/libsolver\_lib.a

${CMAKE\_CURRENT\_SOURCE\_DIR}/../formatter\_lib/build/libformatter.a

)

$ mkdir build

$ cd build

$ cmake ..

\-- CMake Deprecation Warning at CMakeLists.txt:1 (cmake\_minimum\_required):

Compatibility with CMake < 3.10 will be removed from a future version of

CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- The C compiler identification is GNU 14.2.0

\-- The CXX compiler identification is GNU 14.2.0

\-- Detecting C compiler ABI info

\-- Detecting C compiler ABI info - done

\-- Check for working C compiler: /usr/bin/cc - skipped

\-- Detecting C compile features

\-- Detecting C compile features - done

\-- Detecting CXX compiler ABI info

\-- Detecting CXX compiler ABI info - done

\-- Check for working CXX compiler: /usr/bin/c++ - skipped

\-- Detecting CXX compile features

\-- Detecting CXX compile features - done

\-- Configuring done (0.3s)

\-- Generating done (0.0s)

\-- Build files have been written to: /home/egor/EgorMezin/workspace/projects/lab03/lab03/solver\_application/build

$ cmake --build .

\-- \[ 50%] Building CXX object CMakeFiles/solver\_application.dir/equation.cpp.o

\[100%] Linking CXX executable solver\_application

\[100%] Built target solver\_application

(проверка работы)

$ ./solver\_application

1

\-3

2

\---

x1 = 1.000000

\---

x2 = 2.000000

