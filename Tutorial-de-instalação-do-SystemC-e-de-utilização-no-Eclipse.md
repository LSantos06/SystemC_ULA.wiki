Welcome to the SystemC wiki!

Instalação do _SystemC_:
1) http://geekwentfreak-raviteja.rhcloud.com/blog/2010/10/30/593/
2) http://stackoverflow.com/questions/12408882/error-while-loading-shared-libraries-libsystemc-2-3-0-so

Como compilar, sem utilizar o _Eclipse_:

`g++ -I. -I$SYSTEMC_HOME/include -L. -L$SYSTEMC_HOME/lib-linux64 -o example.o example.cpp -lsystemc -lm`

Utilização no ambiente _Eclipse_:
1) https://geekwentfreak-raviteja.rhcloud.com/blog/2011/01/21/eclipse-as-development-environmentide-for-systemc-in-ubuntu/
2) http://stackoverflow.com/questions/24590712/systemc-linker-error-in-eclipseubuntu-14-4-64-bit
