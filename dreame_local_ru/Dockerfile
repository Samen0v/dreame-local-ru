ARG BUILD_FROM
FROM ${BUILD_FROM}
ENV LANG=C.UTF-8 PYTHONUNBUFFERED=1
RUN apk add --no-cache python3 py3-pip curl patch tar && python3 -m venv /opt/venv
COPY requirements.txt /tmp/requirements.txt
RUN /opt/venv/bin/pip install --no-cache-dir -r /tmp/requirements.txt
COPY russian-ui.patch /tmp/russian-ui.patch
RUN mkdir /tmp/upstream && curl -fsSL https://github.com/dwyschka/Dreame-local/archive/cb8b13d132795fdc6a96c7bb904cf30ab2ba1613.tar.gz | tar xz --strip-components=1 -C /tmp/upstream \
 && cd /tmp/upstream && patch -p1 < /tmp/russian-ui.patch \
 && cp -r dreame_local/app /app \
 && rm -rf /app/certs /tmp/upstream /tmp/russian-ui.patch \
 && sed -i 's@str(HERE / "certs" / "server_chain.pem")@"/ssl/dreame-local/server_chain.pem"@; s@str(HERE / "certs" / "server.key")@"/ssl/dreame-local/server.key"@' /app/main.py
COPY run.sh /run.sh
RUN sed -i 's/\r$//' /run.sh && chmod a+x /run.sh
CMD [ "/run.sh" ]
COPY volume.patch /tmp/volume.patch
RUN cd /app && patch -p3 < /tmp/volume.patch && rm /tmp/volume.patch
