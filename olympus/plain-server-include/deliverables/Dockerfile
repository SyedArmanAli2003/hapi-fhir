FROM public.ecr.aws/d3j8x8q7/olympus-base-jvm:latest

WORKDIR /app

COPY . .

ENV LC_ALL=C.UTF-8 \
    LANG=C.UTF-8 \
    TZ=UTC \
    TMPDIR=/tmp \
    HAPI_M2=/opt/m2 \
    MAVEN_OPTS="-Xmx3g" \
    PATH=/opt/maven/bin:$PATH

RUN set -e; \
    if ! command -v mvn >/dev/null 2>&1 || ! mvn -v 2>/dev/null | grep -Eq 'Apache Maven (3\.(9|[1-9][0-9])|[4-9])\.'; then \
      curl -fsSL https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.9.9/apache-maven-3.9.9-bin.tar.gz -o /tmp/maven.tgz; \
      mkdir -p /opt/maven; \
      tar -xzf /tmp/maven.tgz -C /opt/maven --strip-components=1; \
      rm -f /tmp/maven.tgz; \
    fi; \
    mvn -v

RUN set -e; \
    git config --system --add safe.directory '*'; \
    mvn -B -ntp -Dmaven.repo.local=/opt/m2 -P FASTINSTALL install -am \
      -pl hapi-fhir-base,hapi-fhir-server,hapi-fhir-structures-dstu2,hapi-fhir-structures-hl7org-dstu2,hapi-fhir-structures-dstu2.1,hapi-fhir-structures-dstu3,hapi-fhir-structures-r4,hapi-fhir-structures-r4b,hapi-fhir-structures-r5 \
      -Dcheckstyle.skip=true -Dspotless.check.skip=true -Djacoco.skip=true -Denforcer.skip=true -Dlicense.skip=true; \
    mvn -B -ntp -Dmaven.repo.local=/opt/m2 dependency:get -Dartifact=org.apache.maven.surefire:surefire-junit-platform:3.5.6; \
    mvn -B -ntp -Dmaven.repo.local=/opt/m2 dependency:get -Dartifact=org.junit.platform:junit-platform-launcher:6.0.3; \
    mvn -B -ntp -Dmaven.repo.local=/opt/m2 dependency:get -Dartifact=org.junit.platform:junit-platform-launcher:1.12.2; \
    rm -rf /app/*/target /app/*/*/target /app/target; \
    mkdir -p /out; \
    chmod 1777 /out; \
    chmod -R a+rwX /app /opt/m2

CMD ["/bin/bash"]
