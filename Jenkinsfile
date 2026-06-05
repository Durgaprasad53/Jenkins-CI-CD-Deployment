pipeline { agent any 

tools { 
   jdk 'JDK-17' 
} 
 
environment { 
    ANYPOINT_ORG_ID      = '469e9fdb-66a0-442a-bd41-668b21a64f7c' 
    ANYPOINT_ENV_ID      = 'bf27211b-fba9-4474-93da-8b6899bbe590' 
    CONNECTED_APP_ID     = 'c60aada09ed34f2598dae48f26082b78' 
    CONNECTED_APP_SECRET = 'Eccc1Ddf6d02467495879aCA4f75D2DB' 
    EXCHANGE_GROUP_ID    = '6c5ad96b-67a8-4bc6-8bb1-12443d5764e1' 
    ARTIFACT_ID          = 'jenkins-cicd-maven-deployment' 
    ARTIFACT_VERSION     = '1.0.0-SNAPSHOT' 
    APP_NAME             = 'jenkins-cicd-maven-deployment' 
    CH2_REGION           = 'us-east-1' 
    CH2_REPLICAS         = '1' 
    CH2_VCORES           = '0.1' 
    RUNTIME_VERSION      = '4.9.0' 
    TARGET               = 'Cloudhub-US-East-2' 
    MAVEN_SETTINGS       = 'C:\\Users\\Admin\\.m2\\settings.xml' 
} 
 
parameters { 
    choice( 
        name: 'DEPLOY_ENV', 
        choices: ['Dev'], 
        description: 'Select deployment environment' 
    ) 
    booleanParam( 
        name: 'PUBLISH_TO_EXCHANGE', 
        defaultValue: true, 
        description: 'Publish artifact to Anypoint Exchange?' 
    ) 
    booleanParam( 
        name: 'DEPLOY_TO_CLOUDHUB', 
        defaultValue: true, 
        description: 'Deploy to CloudHub 2.0?' 
    ) 
} 
 
stages { 
 
    stage('Checkout') { 
        steps { 
            echo ">>> Checking out source code..." 
            checkout scm 
        } 
    } 
 
    stage('Build and Test') { 
        steps { 
            echo ">>> Building and running MUnit tests..." 
            bat "mvn clean test -s %MAVEN_SETTINGS% -Denv=Sandbox" 
        } 
        post { 
            always { 
                junit testResults: '**/target/surefire-reports/*.xml', 
                      allowEmptyResults: true 
            } 
        } 
    } 
 
    stage('Package') { 
        steps { 
            echo ">>> Packaging MuleSoft application..." 
            bat "mvn package -DskipTests -s %MAVEN_SETTINGS%" 
        } 
    } 
 
    stage('Publish to Exchange') { 
        when { 
            expression { return params.PUBLISH_TO_EXCHANGE } 
        } 
        steps { 
            echo ">>> Publishing artifact to Anypoint Exchange..." 
            bat """ 
                mvn deploy -DskipTests ^ 
                -s %MAVEN_SETTINGS% ^ 
                -Danypoint.platform.client_id=%CONNECTED_APP_ID% ^ 
                -Danypoint.platform.client_secret=%CONNECTED_APP_SECRET% ^ 
                -DrepositoryId=anypoint-exchange-v3 ^ 
                -Durl=https://maven.anypoint.mulesoft.com/api/v3/organizations/%EXCHANGE_GROUP_ID%/maven 
            """ 
        } 
    } 
 
    stage('Deploy to CloudHub 2.0') { 
        when { 
            expression { return params.DEPLOY_TO_CLOUDHUB } 
        } 
        steps { 
            echo ">>> Deploying to CloudHub 2.0 environment: Sandbox..." 
            bat """ 
                mvn deploy -DskipTests ^ 
                -s %MAVEN_SETTINGS% ^ 
                -DmuleDeploy ^ 
                -Danypoint.platform.client_id=%CONNECTED_APP_ID% ^ 
                -Danypoint.platform.client_secret=%CONNECTED_APP_SECRET% ^ 
                -Dcloudhub2.applicationName=%APP_NAME% ^ 
                -Dcloudhub2.target=%TARGET% ^ 
                -Dcloudhub2.region=%CH2_REGION% ^ 
                -Dcloudhub2.replicas=%CH2_REPLICAS% ^ 
                -Dcloudhub2.vCores=%CH2_VCORES% ^ 
                -Dcloudhub2.muleVersion=%RUNTIME_VERSION% ^ 
                -Danypoint.businessGroup=%ANYPOINT_ORG_ID% ^ 
                -Danypoint.environment=Dev
            """ 
        } 
    } 
} 
 
post { 
    success { 
        echo "SUCCESS - Pipeline completed successfully!" 
    } 
    failure { 
        echo "FAILED - Pipeline failed. Check logs above." 
    } 
    always { 
        cleanWs() 
    } 
} 
  

} 