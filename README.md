# helm4-regression-test-chart

## Procedure
```bash
minikube delete --all
minikube start

# Install helm 4.1.3
curl -L https://get.helm.sh/helm-v4.1.3-linux-amd64.tar.gz | \
    tar xvzf - linux-amd64/helm &&
    mv linux-amd64/helm helm4 &&
    rm -rf linux-amd64

# Install helm 3.19.2
curl -L https://get.helm.sh/helm-v3.19.2-linux-amd64.tar.gz | \
    tar xvzf - linux-amd64/helm &&
    mv linux-amd64/helm helm3 &&
    rm -rf linux-amd64

./helm3 --kube-context=minikube upgrade --install test-chart test-chart

kubectl --context=minikube get test

./helm3 --kube-context=minikube upgrade --install test-chart-1 test-chart -f <(cat <<EOF
---
testProperty: test
EOF
)

kubectl --context=minikube get test

./helm3 --kube-context=minikube upgrade --install test-chart-2 test-chart -f <(cat <<EOF
---
testProperty:
EOF
)

kubectl --context=minikube get test

./helm3 --kube-context=minikube upgrade --install test-chart-3 test-chart -f <(cat <<EOF
---
testProperty: null
EOF
)

kubectl --context=minikube get test

./helm4 --skip-crds --kube-context=minikube upgrade --install test-chart-4 test-chart -f <(cat <<EOF
---
testProperty: test
EOF
)

kubectl --context=minikube get test

./helm4 --skip-crds  --kube-context=minikube upgrade --install test-chart-5 test-chart -f <(cat <<EOF
---
testProperty:
EOF
)

kubectl --context=minikube get test


./helm4 --skip-crds  --kube-context=minikube upgrade --install test-chart-6 test-chart -f <(cat <<EOF
---
testProperty: null
EOF
)

kubectl --context=minikube get test
```