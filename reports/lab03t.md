## Laboratory work III(Tutorial)

\## Laboratory work III(Tutorial)

Данная лабораторная работа посвещена изучению систем автоматизации сборки проекта на примере CMake

(Вводные данные "$"

Выходные данные "--"

Вводные данные в cat ">")

$ export GITHUB\_USERNAME=EgorMezin

$ cd ${GITHUB\_USERNAME}/workspace

$ pushd .

\-- \~/EgorMezin/workspace \~/EgorMezin/workspace

$ source scripts/activate

$ git clone https://github.com/${GITHUB\_USERNAME}/lab02.git projects/lab03

$ cd projects/lab03

$ git remote remove origin

$ git remote add origin https://github.com/${GITHUB\_USERNAME}/lab03.git

$ g++ -std=c++11 -I./include -c sources/print.cpp

$ ls print.o

\-- print.o

$ nm print.o | grep print

\-- 0000000000000000 T \_Z5printRKNSt7\_\_cxx1112basic\_stringIcSt11char\_traitsIcESaIcEEERSo

0000000000000026 T \_Z5printRKNSt7\_\_cxx1112basic\_stringIcSt11char\_traitsIcESaIcEEERSt14basic\_ofstreamIcS2\_E

$ ar rvs print.a print.o

\-- ar: создаётся print.a

a - print.o

$ file print.a

\-- print.a: current ar archive

$ g++ -std=c++11 -I./include -c examples/example1.cpp

$ ls example1.o

\-- example.o

$ g++ example1.o print.a -o example1

$ ./example1 \&\& echo

\-- hello

$ g++ -std=c++11 -I./include -c examples/example2.cpp

$ nm example2.o

\-- 0000000000000000 V DW.ref.\_\_gxx\_personality\_v0

U \_\_gxx\_personality\_v0

0000000000000000 T main

U \_Unwind\_Resume

U \_Z5printRKNSt7\_\_cxx1112basic\_stringIcSt11char\_traitsIcESaIcEEERSt14basic\_ofstreamIcS2\_E

U \_ZNSt14basic\_ofstreamIcSt11char\_traitsIcEEC1EPKcSt13\_Ios\_Openmode

U \_ZNSt14basic\_ofstreamIcSt11char\_traitsIcEED1Ev

0000000000000000 W \_ZNSt15\_\_new\_allocatorIcED1Ev

0000000000000000 W \_ZNSt15\_\_new\_allocatorIcED2Ev

0000000000000000 n \_ZNSt15\_\_new\_allocatorIcED5Ev

U ZNSt7\_\_cxx1112basic\_stringIcSt11char\_traitsIcESaIcEEC1EPKcRKS3

U \_ZNSt7\_\_cxx1112basic\_stringIcSt11char\_traitsIcESaIcEED1Ev

U \_ZSt21ios\_base\_library\_initv

0000000000000000 r \_ZStL19piecewise\_construct

$ g++ example2.o print.a -o example2

$ ./example2

$ cat log.txt \&\& echo

\-- hello

$ rm -rf example1.o example2.o print.o

$ rm -rf print.a

$ rm -rf example1 example2

$ rm -rf log.txt

$ cat > CMakeLists.txt <<EOF

> cmake\_minimum\_required(VERSION 3.4)

> project(print)

> EOF

$ cat >> CMakeLists.txt <<EOF

> set(CMAKE\_CXX\_STANDARD 11)

> set(CMAKE\_CXX\_STANDARD\_REQUIRED ON)

> EOF

$ cat >> CMakeLists.txt <<EOF

> add\_library(print STATIC \\${CMAKE\_CURRENT\_SOURCE\_DIR}/sources/print.cpp)

> EOF

$ cat >> CMakeLists.txt <<EOF

> include\_directories(\\${CMAKE\_CURRENT\_SOURCE\_DIR}/include)

> EOF

$ cmake -H. -B\_build

\-- CMake Deprecation Warning at CMakeLists.txt:1 (cmake\_minimum\_required):

&#x20; Compatibility with CMake < 3.10 will be removed from a future version of

&#x20; CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- Configuring done (0.1s)

\-- Generating done (0.0s)

\-- Build files have been written to: /home/egor/EgorMezin/workspace/projects/lab03/\_build

$ cmake --build \_build

\-- \[100%] Built target print

$ cat >> CMakeLists.txt <<EOF

> add\_executable(example1 \\${CMAKE\_CURRENT\_SOURCE\_DIR}/examples/example1.cpp)

> add\_executable(example2 \\${CMAKE\_CURRENT\_SOURCE\_DIR}/examples/example2.cpp)

> EOF

$ cat >> CMakeLists.txt <<EOF

> target\_link\_libraries(example1 print)

> target\_link\_libraries(example2 print)

> EOF

$ cmake --build \_build

\-- CMake Deprecation Warning at CMakeLists.txt:1 (cmake\_minimum\_required):

&#x20; Compatibility with CMake < 3.10 will be removed from a future version of

&#x20; CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- Configuring done (0.0s)

\-- Generating done (0.0s)

\-- Build files have been written to: /home/egor/EgorMezin/workspace/projects/lab03/\_build

\[ 33%] Built target print

\[ 66%] Built target example1

\[100%] Built target example2

$ cmake --build \_build --target print

\-- \[100%] Built target print

$ cmake --build \_build --target example1

\-- \[ 50%] Built target print

\[100%] Built target example1

$ cmake --build \_build --target example2

\-- \[ 50%] Built target print

\[100%] Built target example2

$ ls -la \_build/libprint.a

\-- -rw-rw-r-- 1 egor egor 2110 апр 29 14:33 \_build/libprint.a

$ \_build/example1 \&\& echo

\-- hello

$ \_build/example2

$ cat log.txt \&\& echo

\-- hello

$ rm -rf log.txt

$ git clone https://github.com/tp-labs/lab03 tmp

\-- Клонирование в «tmp»...

remote: Enumerating objects: 91, done.

remote: Counting objects: 100% (30/30), done.

remote: Compressing objects: 100% (9/9), done.

remote: Total 91 (delta 23), reused 21 (delta 21), pack-reused 61 (from 1)

Получение объектов: 100% (91/91), 1.02 МиБ | 1.47 МиБ/с, готово.

Определение изменений: 100% (41/41), готово.

$ mv -f tmp/CMakeLists.txt .

$ rm -rf tmp

$ cat CMakeLists.txt

\-- cmake\_minimum\_required(VERSION 3.4)

set(CMAKE\_CXX\_STANDARD 11)

set(CMAKE\_CXX\_STANDARD\_REQUIRED ON)

option(BUILD\_EXAMPLES "Build examples" OFF)

project(print)

add\_library(print STATIC ${CMAKE\_CURRENT\_SOURCE\_DIR}/sources/print.cpp)

target\_include\_directories(print PUBLIC

$<BUILD\_INTERFACE:${CMAKE\_CURRENT\_SOURCE\_DIR}/include>

$<INSTALL\_INTERFACE:include>

)

if(BUILD\_EXAMPLES)

file(GLOB EXAMPLE\_SOURCES "${CMAKE\_CURRENT\_SOURCE\_DIR}/examples/\*.cpp")

foreach(EXAMPLE\_SOURCE ${EXAMPLE\_SOURCES})

get\_filename\_component(EXAMPLE\_NAME ${EXAMPLE\_SOURCE} NAME\_WE)

add\_executable(${EXAMPLE\_NAME} ${EXAMPLE\_SOURCE})

target\_link\_libraries(${EXAMPLE\_NAME} print)

install(TARGETS ${EXAMPLE\_NAME}

RUNTIME DESTINATION bin

)

endforeach(EXAMPLE\_SOURCE ${EXAMPLE\_SOURCES})

endif()

install(TARGETS print

EXPORT print-config

ARCHIVE DESTINATION lib

LIBRARY DESTINATION lib

)

install(DIRECTORY ${CMAKE\_CURRENT\_SOURCE\_DIR}/include/ DESTINATION include)

install(EXPORT print-config DESTINATION cmake)

$ cmake -H. -B\_build -DCMAKE\_INSTALL\_PREFIX=\_install

\-- CMake Deprecation Warning at CMakeLists.txt:1 (cmake\_minimum\_required):

Compatibility with CMake < 3.10 will be removed from a future version of

CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax

to tell CMake that the project requires at least <min> but has been updated

to work with policies introduced by <max> or earlier.



\-- Configuring done (0.0s)

\-- Generating done (0.0s)

\-- Build files have been written to: /home/egor/EgorMezin/workspace/projects/lab03/\_build

$ cmake --build \_build --target install

\-- \[100%] Built target print

Install the project...

\-- Install configuration: ""

\-- Up-to-date: /home/egor/EgorMezin/workspace/projects/lab03/\_install/lib/libprint.a

\-- Up-to-date: /home/egor/EgorMezin/workspace/projects/lab03/\_install/include

\-- Up-to-date: /home/egor/EgorMezin/workspace/projects/lab03/\_install/include/print.hpp

\-- Up-to-date: /home/egor/EgorMezin/workspace/projects/lab03/\_install/cmake/print-config.cmake

\-- Up-to-date: /home/egor/EgorMezin/workspace/projects/lab03/\_install/cmake/print-config-noconfig.cmake

$ tree \_install

\-- \_install

├── cmake

│   ├── print-config.cmake

│   └── print-config-noconfig.cmake

├── include

│   └── print.hpp

└── lib

└── libprint.a

4 directories, 4 files

$ git add CMakeLists.txt

$ git commit -m"added CMakeLists.txt"

$ git push origin master

$ popd

\-- \~/EgorMezin/workspace

$ export LAB\_NUMBER=03

$ export LAB\_NUMBER=03

$ git clone https://github.com/tp-labs/lab${LAB\_NUMBER} tasks/lab${LAB\_NUMBER}

$ mkdir reports/lab${LAB\_NUMBER}

$ cp tasks/lab${LAB\_NUMBER}/README.md reports/lab${LAB\_NUMBER}/REPORT.md

$ cd reports/lab${LAB\_NUMBER}

$ edit REPORT.md

$ gist REPORT.md

\-- https://gist.github.com/EgorMezin/9d98d17b0987b886833dc9299be07752

