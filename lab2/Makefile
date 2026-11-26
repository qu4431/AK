CC=g++
CFLAGS=-c -Wall
LIB = libcalculator.a
SOURCES=main.cpp calculator.cpp
OBJECTS=$(SOURCES:.cpp=.o)
TARGET=Lab2CalculatorApp

all: $(TARGET)

$(LIB): calculator.o
	$(AR) rcs $@ $^

$(TARGET): $(OBJECTS) $(LIB)
	$(CC) $(OBJECTS) -o $(TARGET) -L. -lcalculator

%.o: %.cpp
	$(CC) $(CFLAGS) $< -o $@

clean:
	rm -f $(OBJECTS) $(TARGET) $(LIB)

.PHONY: all clean