FROM postgres:17

# On first start, PostgreSQL creates this database and user.
# The password is not stored in the image; it is passed with the docker run command
ENV POSTGRES_DB=mytracker
ENV POSTGRES_USER=mytracker

EXPOSE 5432
