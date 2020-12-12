Ну как CarModels -> ... -> CarVariants а в API потом быть endpoint Get model variants GET /api/models/{id} - сдесь на выходе должны быть какието ModeVariants или все-таки CarVariants?

Опять же... с моделями имеем endpoint .../modelS а в случае с банковскими кредитами endpoint уже .../bankLoan - единственное число.. - где логика? Тоже самое с order - здесь подразумевается что будет один единственный endpoint POST или ...

опять же... в случае с variants end point имхо логичнее сделать .../models/{id}/variants

Что значит "Calculate BankLoan GET /api/bankLoan" - это же GET... по сути этот метод должен взять из базы кредит и просто вернуть его - в даном случае end point вообще непонятно как определен (точнее понятно)... - должны ж быть скорее всего доп параметры....?