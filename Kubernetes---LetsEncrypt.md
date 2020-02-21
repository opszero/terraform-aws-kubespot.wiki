Kubernetes + LetsEncrypt {#f19f .graf .graf--h3 .graf--leading .graf--title name="f19f"}
Recently when migrating a client from AWS to Google Cloud we ran into an
issue. While Kubernetes Kops on AWS allows you to use the AWS
Certificate Manager to generate and handle SSL certificates, Google
Cloud doesn't have the equivalent. We had to either use certificates we
obtain or use LetsEncrypt. We think LetsEncrypt rocks so we decided to
go with it.
To allow for this we needed to do the following:

- [Obtain a Certificate and store it]{#5531}
- [Renew certificates]{#ff29}
- [Generate a Kubernetes secret so that we can use it with our
- apps.]{#c37e}

So we created several scripts that allow for this to happen.
opszero/kube-letsencrypt\
kube-letsencrypt - Use Let\'s Encrypt to generate a SSL Cert to be used
in
Kubernetesgithub.com{.markup--anchor
.markup--mixtapeEmbed-anchor}{.js-mixtapeImage
.mixtapeImage .u-ignoreBlock}
Obtain a Certificate {#6bb6 .graf .graf--h4 .graf-after--mixtapeEmbed name="6bb6"}

    make obtain-cert DOMAIN=app.opszero.com

Generate a Kubernetes Secret {#aa76 .graf .graf--h4 .graf-after--pre name="aa76"}

    make generate-cert DOMAIN=app.opszero.com
    make kube-secret

Renew a Certificate {#8852 .graf .graf--h4 .graf-after--pre name="8852"}

    make renew-cert DOMAIN=app.opszero.com

Use the Certificate in Your Pod {#fe64 .graf .graf--h4 .graf-after--pre name="fe64"}

    kubectl describe secret letsencrypt-app-opszero-com

\
View original.
Exported from Medium on May 28, 2019.

Left segments. {#left-segments. .p-name}

LGBT

----------


----------

Packaging AWS Lambda Libraries with ParkingSpot: Data Science Libraries Numpy, Scipy and Pandas {#4b59 .graf .graf--h3 .graf--leading .graf--title name="4b59"}
AWS Lambda runs in an Amazon
Linux{.markup--anchor
.markup--p-anchor} environment which if you are used to Ubuntu, Debian
or another Linux is not something that you use commonly. However, we are
big believers in using AWS Lambda and other serverless technologies to
augment your server based architecture to reduce costs.
We created ParkingSpot to reduce your EC2 costs and use ParkingSpot to
build ParkingSpot. Computing over 90 million Spot prices needs a
powerful machine. We run this computation with a combination of Go and
Python specifically Pandas. However, we realize that we could reduce our
cost even further by using AWS Lambda to do a lot of this computation.
We do not servers at all and we could use serverless technologies.
We use Go to split the large file into smaller files which can more
easily computed on. Then we run Python scripts to compute results for
each instance and region. We wanted to speed this process up as
computing this many resources should not be limited by a single computer
and having a data pipeline software like EMR just seems a bit excessive.
So we wanted to see if AWS Lambda could be used post the Go splitting
job. This would something like this:

1. [Go splits the CSV file containing time series data based on various
2. criteria.]{#3611}
3. [Upload the split files to S3. There are 48 instance types across 25
4. availability zones and 2 operating systems so around 2400
5. entries.]{#a67a}
6. [The upload to S3 should trigger an AWS Lambda function which will
7. run the Python scripts that rely on Pandas.]{#dee9}

The first problem we have is we need to package Pandas, Numpy and Scipy.
We are going to just create a general data science package so we can
data science with Lambda in the future.
Building the Lambda Libraries {#5b32 .graf .graf--h4 .graf-after--p name="5b32"}
We want to build these libraries and want to make it as easy as possible
to do so.
\
View original.
Exported from Medium on May 28, 2019.

ProcFS Tuning with Acksin {#procfs-tuning-with-acksin .p-name}

Tuning the Linux Kernel via ProcFS tends to be dark magic. It is not
intuitive what needs changing, and a lot of the settings don't have...

----------
![](https://cdn-images-1.medium.com/max/1200/1*m0_LP6bcNEN_ZPBad6ekfA.jpeg)

{.graf-image}


----------


----------
