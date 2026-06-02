NAME=alpine-john
CONTAINER=container-john

all: build run

build:
	podman build -t $(NAME) .

run:
	podman run -it --name $(CONTAINER) $(NAME)

start:
	podman start -ia $(CONTAINER)

stop:
	podman stop $(CONTAINER)

clean:
	podman rm -f $(CONTAINER) || true
	podman rmi -f $(NAME) || true

restart: stop start

re: clean build run