FROM redhat/ubi9
RUN dnf install nginx -y
# CMD used to run the container, it executed at the time of running the container. it will not run at the time of building the image.
CMD ["nginx", "-g", "daemon off;"]


