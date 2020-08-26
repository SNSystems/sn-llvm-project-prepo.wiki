%.svg: %.dot
	dot -T svg -o $@ $<
IMAGES = f.svg say_hello.svg setto.svg
.PHONY: all
all: $(IMAGES)
.PHONY: clean
clean:
	-rm -f $(IMAGES)

