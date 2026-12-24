FROM almalinux:9
RUN dnf install nginx -y && dnf clean all
# EXPOSE is used to display the port information of the container, it will not open the port, but it will display the port information of the container. It is used for documentation purposes.
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]