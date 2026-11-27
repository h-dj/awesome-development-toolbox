```text

kubectl apply -f ibm-mq.yaml

kubectl delete -f ibm-mq.yaml


https://192.168.56.80:32443/
https://192.168.56.80:32444/ibmmq/console/#/

admin
passw0rd

-- 查看channel

kubectl exec -it -n dev deploy/ibm-mq -- bash -c "echo 'DISPLAY CHANNEL(*) CHLTYPE(SVRCONN)' | runmqsc QM1"

MQ_QMGR_NAME: QM1
MQ_APP_PASSWORD: 123456
MQ_ADMIN_PASSWORD: 123456

这里只是默认 app 用户
channel 默认还是 DEV.APP.SVRCONN



docker 部署
docker run \
  --name ibm-mq \
  --env LICENSE=accept \
  --env MQ_QMGR_NAME=QM1 \
  --env MQ_APP_PASSWORD=123456 \
  --publish 1414:1414 \
  --publish 9443:9443 \
  --detach \
  txv70/ibm-messaging:9.3.2.0-r2

```