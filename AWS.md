# Services

## EC2
- [How to deploy Node.js application on AWS with Github](https://sumantmishra.medium.com/how-to-deploy-node-js-app-on-aws-with-github-db99758294f1)

## Amazon Aurora

- [Amazon Aurora이란 무엇인가요?](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)

> Amazon Aurora(Aurora)는 MySQL 및 PostgreSQL과 호환되는 완전 관리형 관계형 데이터베이스 엔진입니다. MySQL 및 PostgreSQL이 이 고급 상용 데이터베이스의 속도와 안정성을 오픈 소스 데이터베이스의 단순성 및 비용 효율성과 어떻게 결합하는지 이미 알고 계실 것입니다. 오늘날 기존 MySQL 및 PostgreSQL 데이터베이스에 사용되는 코드, 도구 및 애플리케이션 모두 Aurora에서도 사용할 수 있습니다. 일부 워크로드의 경우 Aurora은 기존 애플리케이션을 거의 변경하지 않고도 MySQL의 처리량을 최대 5배, PostgreSQL의 처리량을 최대 3배 제공할 수 있습니다.

## Step Functions

[link](https://aws.amazon.com/ko/step-functions/)

> AWS Step Functions는 개발자가 AWS 서비스를 사용하여 분산 애플리케이션을 구축하고, IT 및 비즈니스 프로세스를 자동화하며, 데이터 및 기계 학습 파이프라인을 구축할 수 있도록 지원하는 시각적 로우 코드 워크플로 서비스입니다. 워크플로는 실패, 재시도, 병렬화, 서비스 통합 및 관찰 가능성을 관리해 개발자가 고부가가치 비즈니스 로직에 집중할 수 있도록 합니다.

![image](https://user-images.githubusercontent.com/24871719/187839981-e3e7f754-90f6-456b-a6f8-03d46682b796.png)

- [The AWS Step Functions Workshop](https://catalog.workshops.aws/stepfunctions/en-US)

## [Textract](https://aws.amazon.com/ko/textract/)

>Amazon Textract는 스캔한 문서에서 텍스트, 필기 및 데이터를 자동으로 추출하는 기계 학습(ML) 서비스입니다. 단순한 광학 문자 인식(OCR) 이상으로 양식 및 표의 데이터를 식별하고 이해하며 추출합니다. 오늘날 많은 회사에서 PDF, 이미지, 표 및 양식과 같은 스캔 문서에서 또는 수동 구성이 필요한 간단한 OCR 소프트웨어(양식이 변경되면 종종 업데이트해야 함)를 통해 데이터를 수동으로 추출합니다. 이렇게 비용이 많이 드는 수동 프로세스를 해결하기 위해 Textract는 기계 학습을 사용하여 모든 유형의 문서를 즉시 읽고 처리함으로써 수동 작업 없이도 텍스트, 필기, 테이블 및 기타 데이터를 정확하게 추출합니다. 따라서 대출 처리 자동화든, 인보이스와 영수증에서 정보 추출이든 관계없이 신속하게 문서 처리를 자동화하고 추출된 정보에 대해 조치를 취할 수 있습니다. Textract는 몇 시간, 며칠이 아닌 단 몇 분 만에 데이터를 추출할 수 있습니다. 또한 Amazon Augmented AI로 사람의 검토를 추가하여 모델을 감독하고 민감한 데이터를 확인할 수 있습니다.

## [API Gateway](https://aws.amazon.com/ko/api-gateway/)

>Amazon API Gateway는 어떤 규모에서든 개발자가 API를 손쉽게 생성, 게시, 유지 관리, 모니터링 및 보안 유지할 수 있도록 하는 완전관리형 서비스입니다. API는 애플리케이션이 백엔드 서비스의 데이터, 비즈니스 로직 또는 기능에 액세스할 수 있는 "정문" 역할을 합니다. API Gateway를 사용하면 실시간 양방향 통신 애플리케이션이 가능하도록 하는 RESTful API 및 WebSocket API를 작성할 수 있습니다. API Gateway는 컨테이너식 서버리스 워크로드 및 웹 애플리케이션을 지원합니다.

## [Dynamo](https://aws.amazon.com/ko/dynamodb/)

## [Identity and Access Management(IAM)](https://aws.amazon.com/ko/iam/)

- [IAM 이란 무엇입니까?](https://docs.aws.amazon.com/ko_kr/IAM/latest/UserGuide/introduction.html)

## [Elastic Beanstalk](https://aws.amazon.com/ko/elasticbeanstalk/)

- [AWS Elastic Beanstalk란 무엇입니까?](https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/Welcome.html)

## [Secrets Manager](https://aws.amazon.com/ko/secrets-manager/)

- [AWS Secrets Manager란 무엇입니까?](https://docs.aws.amazon.com/ko_kr/secretsmanager/latest/userguide/intro.html)

## [X-Ray](https://aws.amazon.com/ko/xray/)

>AWS X-Ray는 개발자가 마이크로 서비스 아키텍처를 사용해 구축된 애플리케이션과 같은 프로덕션 분산 애플리케이션을 분석하고 디버그하는 데 도움이 됩니다. X-Ray를 사용해 자신이 개발한 애플리케이션과 기본 서비스가 성능 문제와 오류의 근본 원인 식별과 문제 해결을 올바로 수행하는지 파악할 수 있습니다. X-Ray는 요청이 애플리케이션을 통과함에 따라 요청에 대한 엔드 투 엔드 뷰를 제공하고 애플리케이션의 기본 구성 요소를 맵으로 보여줍니다. X-Ray를 사용하여 간단한 3-티어 애플리케이션에서부터 수천 개의 서비스로 구성된 복잡한 마이크로 서비스 애플리케이션에 이르기까지, 개발 중인 애플리케이션과 프로덕션에 적용된 애플리케이션 모두 분석할 수 있습니다.

# Readings

## 요즘IT

- [AWS로 클라우드 시작하기](https://yozm.wishket.com/magazine/detail/1318/)
- [개발자를 위한 AWS 클라우드 보안](https://yozm.wishket.com/magazine/detail/1629/)

# AWS CLI

## [aws-shell](https://github.com/awslabs/aws-shell)

The interactive productivity booster for the AWS CLI

- Autocomplete for aws cli

## Miscellaneous

- List of all profiles

`aws configure list-profiles`



# Educations

## Events

- [AWS Events and Web Seminars](https://aws.amazon.com/ko/events/?nc2=h_ql_ev_ev)

> AWS는 온라인 및 오프라인 이벤트를 주최하여 클라우드 컴퓨팅 커뮤니티가 AWS 전문가와 공동 작업하고 학습할 수 있도록 하나로 연결해 줍니다.

- [AWS Builders Korea Program](https://aws.amazon.com/ko/events/seminars/aws-builders/)

> AWS Builders Korea Program을 소개합니다!
> AWS 에서는 클라우드에 관심이 있으신 한국 고객분들을 위해 클라우드 기초부터 기본, 심화 및 특집 과정을 제공합니다.
>
> 클라우드 서비스가 생소한 분들을 위한 기초 과정,
> 클라우드 기본 서비스 교육이 필요하신 분들을 위한 기본 과정,
> 더욱 다양한 서비스와 고급 사용법을 익히기 위한 심화 과정,
> 고객 사례와 기업규모별, 특정 산업군 맞춤형 콘텐츠 등을 제공하는 특별 과정까지!
>
> 한국 고객분들을 위해 온라인으로 진행되는 AWS Builders Korea Program을 통해 AWS 클라우드에 대한 새로운 지식을 접하고 업무와 사업에 응용할 수 있는 인사이트를 얻어가시길 바랍니다.

- [**AWS**OME DAY](https://aws.amazon.com/ko/events/awsome-day/awsome-day-online/)

> 클라우드 여정을 시작하기 위한 필수 교육
> AWSome Day 온라인 컨퍼런스는 AWS 테크니컬 트레이너들이 진행하는 1일 무료 클라우드 교육 행사로 AWS 클라우드 개념, 핵심 AWS 서비스, 그리고 이러한 서비스를 통해 다양한 응용 분야 및 산업에서 혁신을 이루고 AWS 클라우드에서 성공을 가속화할 수 있는 방법을 소개해 드립니다.

## Catalogs

- [The AWS Step Functions Workshop
](https://catalog.workshops.aws/stepfunctions/en-US)

# Related Technologies

## [Serverless](https://www.serverless.com)

>All-in-one development solution for auto-scaling apps on AWS Lambda 

## [Terraform](https://www.terraform.io/)

>Terraform codifies cloud APIs into declarative configuration files.

- [젯브레인 IDE로 쾌적한 테라폼 코딩 환경 구축](https://www.44bits.io/ko/post/what-is-the-best-editor-that-supports-terraform)

- Configure AWS SSO named profile

`aws configure sso`

# Terminologies

- ARNs (Amazon Resource Names)

>Amazon Resource Names (ARNs) uniquely identify AWS resources. We require an ARN when you need to specify a resource unambiguously across all of AWS, such as in IAM policies, Amazon Relational Database Service (Amazon RDS) tags, and API calls.



