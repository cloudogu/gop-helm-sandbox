#!groovy
// sbom-lib is configured as Global Trusted Pipeline Library on the in-house Jenkins.
@Library(['github.com/cloudogu/ces-build-lib@bc16ce2e', 'sbom-lib@1.0.0'])
import com.cloudogu.ces.cesbuildlib.*

pipeline {
    agent {
        label 'docker'
    }

    parameters {
        booleanParam(defaultValue: false, name: 'performRelease', description: 'Releases the chart version from Chart.yaml, which must not be tagged yet. Builds of main do this without the parameter. Outside the main branch, hover over the Resolve release stage in the stage view and click Confirm within 5 minutes, otherwise the build is aborted.')
    }

    environment {
        HELM_IMAGE = 'ghcr.io/cloudogu/helm:3'
        ORAS_IMAGE = 'ghcr.io/oras-project/oras:v1.3.4'
        GOLANG_IMAGE = 'golang:1.25-alpine'
        GITHUB_REPOSITORY = sh(script: "git remote get-url origin | sed -E 's#^(git@github.com:|https://github.com/)##; s#[.]git\$##'", returnStdout: true).trim()
        CHART_VERSION = sh(script: "grep '^version:' Chart.yaml | awk '{print \$2}'", returnStdout: true).trim()
        CHART_NAME = sh(script: "grep '^name:' Chart.yaml | awk '{print \$2}'", returnStdout: true).trim()
    }

    stages {
        stage('Chart') {
            agent {
                docker {
                    image "${env.HELM_IMAGE}"
                    args '--entrypoint=""'
                    reuseNode true
                }
            }
            stages {
                stage('Validate Chart') {
                    steps {
                        sh '''
                            helm version
                            helm lint .
                        '''
                    }
                }

                stage('Run Unit Tests') {
                    steps {
                        sh '''
                            helm plugin install https://github.com/helm-unittest/helm-unittest > /dev/null
                            helm unittest .
                        '''
                    }
                }

                stage('Package Chart') {
                    steps {
                        sh '''
                            helm package .
                        '''
                        archiveArtifacts artifacts: "*.tgz", fingerprint: true
                    }
                }
            }
        }

        stage('Resolve release') {
            when {
                anyOf {
                    branch 'main'
                    expression { return params.performRelease }
                }
            }
            steps {
                script {
                    // A chart version without tag on the remote is released. Asking the remote means a local tag
                    // left over from an aborted release build in a reused workspace does not block a retry.
                    def tagged = sh(script: 'git ls-remote --tags --refs origin "refs/tags/$CHART_VERSION"', returnStdout: true).trim()
                    if (tagged && params.performRelease) {
                        error("Chart version ${env.CHART_VERSION} is already released - set an unreleased version in Chart.yaml.")
                    }
                    env.RELEASE = tagged ? 'false' : 'true'
                    if (env.RELEASE == 'true' && env.BRANCH_NAME != 'main') {
                        timeout(time: 5, unit: 'MINUTES') {
                            input message: "WARNING: Chart version ${env.CHART_VERSION} would be released from branch '${env.BRANCH_NAME}', not 'main'. Continue?",
                                    ok: 'Release from non-main branch'
                        }
                    }
                    echo(env.RELEASE == 'true' ? "Releasing chart version ${env.CHART_VERSION}" : "Chart version ${env.CHART_VERSION} is already released")
                }
            }
        }

        stage('Release') {
            when {
                expression { return env.RELEASE == 'true' }
            }
            steps {
                script {
                    def sbom = "${sbomName()}.cdx.json"
                    sbomGenerateChart(chart: "${env.CHART_NAME}-${env.CHART_VERSION}.tgz", name: sbomName(),
                            helmImage: env.HELM_IMAGE, orasImage: env.ORAS_IMAGE, credentialsId: 'cesmarvin-ghcr')
                    sbomSign(file: sbom, credentialsId: 'cesmarvin_signing_gpg_privkey')
                    signTag(env.CHART_VERSION)

                    withCredentials([usernamePassword(
                            credentialsId: 'cesmarvin-ghcr',
                            usernameVariable: 'GH_USERNAME',
                            passwordVariable: 'GH_TOKEN'
                    )]) {
                        docker.image(env.GOLANG_IMAGE).inside("--entrypoint '' -u 0:0") {
                            // The tag is not pushed yet, so a draft is not bound to it. The tag is pushed once the release is complete.
                            // A draft left over from an aborted release build is removed, so a retry with the same version works.
                            sh '''
                                apk add --no-cache github-cli
                                if [ "$(gh release view "$CHART_VERSION" --repo "$GITHUB_REPOSITORY" --json isDraft -q .isDraft 2>/dev/null)" = "true" ]; then
                                    gh release delete "$CHART_VERSION" --repo "$GITHUB_REPOSITORY" --yes
                                fi
                                gh release create "$CHART_VERSION" \
                                    --repo "$GITHUB_REPOSITORY" \
                                    --target "$GIT_COMMIT" \
                                    --title "$CHART_VERSION" \
                                    --generate-notes \
                                    --draft
                            '''
                        }
                        sbomPublish(file: sbom, repository: env.GITHUB_REPOSITORY, tag: env.CHART_VERSION, credentialsId: 'cesmarvin-ghcr', image: env.GOLANG_IMAGE)

                        // gop-helm-sandbox has the same chart name, so it pushes below its own path, not over the released chart.
                        def helmRepo = env.GITHUB_REPOSITORY == 'cloudogu/gop-helm' ? 'ghcr.io/cloudogu' : "ghcr.io/${env.GITHUB_REPOSITORY}"
                        def chartDigest
                        withEnv(["HELM_REPO_URL=${helmRepo}"]) {
                            docker.image(env.HELM_IMAGE).inside('--entrypoint=""') {
                                // Only the digest goes to stdout, it binds the attached SBOM to exactly the pushed chart.
                                chartDigest = sh(returnStdout: true, script: '''
                                    printf '%s' "$GH_TOKEN" | helm registry login "${HELM_REPO_URL%%/*}" -u "$GH_USERNAME" --password-stdin >&2

                                    if helm pull oci://${HELM_REPO_URL}/${CHART_NAME} --version $CHART_VERSION -d "$(mktemp -d)" >&2; then
                                        echo "Error: Chart version already exists in repository" >&2
                                        exit 1
                                    fi

                                    helm push "${CHART_NAME}-${CHART_VERSION}.tgz" oci://${HELM_REPO_URL} > helm-push.log 2>&1 || { cat helm-push.log >&2; exit 1; }
                                    cat helm-push.log >&2
                                    sed -n 's/^Digest: //p' helm-push.log
                                ''').trim()
                            }
                        }
                        sbomAttach(file: sbom, image: "${helmRepo}/${env.CHART_NAME}@${chartDigest}", credentialsId: 'cesmarvin-ghcr', orasImage: env.ORAS_IMAGE)
                        currentBuild.description = "${helmRepo}/${env.CHART_NAME}:${env.CHART_VERSION}"

                        // Chart and SBOM assets exist: push the signed tag and make the draft release public.
                        sh '''
                            git -c credential.helper='!f() { echo username=$GH_USERNAME; echo password=$GH_TOKEN; }; f' push origin "$CHART_VERSION"
                        '''
                        docker.image(env.GOLANG_IMAGE).inside("--entrypoint '' -u 0:0") {
                            sh '''
                                apk add --no-cache github-cli
                                gh release edit "$CHART_VERSION" --repo "$GITHUB_REPOSITORY" --draft=false
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                mailIfStatusChanged(new Git(this).commitAuthorEmail)
            }
        }
    }
}

// Creates a local annotated tag signed with the GPG key of the build user. The tag is not pushed.
void signTag(String tagName) {
    withEnv(["TAG_TO_SIGN=${tagName}"]) {
        // The key is stored with literal "\n" sequences, printf '%b' expands them
        withCredentials([string(credentialsId: 'cesmarvin_signing_gpg_privkey', variable: 'GPG_KEY')]) {
            sh '''
                export GNUPGHOME="$(mktemp -d)"
                trap 'gpgconf --kill gpg-agent; rm -rf "$GNUPGHOME"' EXIT
                printf '%b' "$GPG_KEY" | gpg --batch --import
                KEY_ID=$(gpg --list-secret-keys --with-colons | awk -F: '/^sec/ {print $5; exit}')
                # Tagger identity must match the key's UID, taken from the key itself
                UID_STR=$(gpg --list-secret-keys --with-colons "$KEY_ID" | awk -F: '/^uid/ {print $10; exit}')
                export GIT_COMMITTER_NAME="${UID_STR% <*}"
                export GIT_COMMITTER_EMAIL="${UID_STR##*<}"; GIT_COMMITTER_EMAIL="${GIT_COMMITTER_EMAIL%>}"
                git tag -d "$TAG_TO_SIGN" 2>/dev/null || true
                git -c user.signingkey="$KEY_ID" tag -s "$TAG_TO_SIGN" -m "$TAG_TO_SIGN"
            '''
        }
    }
}

// Base name of the SBOM files, named like the release assets.
String sbomName() {
    return "${env.CHART_NAME}-${env.CHART_VERSION}.sbom"
}
