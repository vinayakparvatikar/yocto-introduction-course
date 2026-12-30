# target: prerequisites
#	command

CROSS_COMPILE ?=
CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall

.PHONY: all clean

all: hello

libmessage.so: message.o
	$(CC) -shared -o $@ $<

message.o: message.c
	$(CC) -Wall -fPIC -c $< -o $@

main.o: main.c message.h
	$(CC) -Wall -c $< -o $@

hello: main.o libmessage.so
	$(CC) -o $@ $< -L. -lmessage -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f hello libmessage.so *.o