To build applications, create an environment using the following commands:

mkdir riot
cd riot
git clone https://github.com/named-data-iot/RIOT
git clone https://github.com/named-data-iot/ndn-riot

Afterwards, you can create RIOT-OS applications based on the template in ndn-riot-examples directory:

git clone https://github.com/named-data-iot/ndn-riot-examples
cd ndn-riot-examples
cp -r ndn-template <YOUR-APP>
cd <YOUR-APP>
... add necessary files ...
make <FLAGS_REQUIRED>

![test](https://github.com/peurpdapeurp/test-wiki-repo)

![asdf](https://github.com/peurpdapeurp/test-wiki-repo/blob/master/Current%20Tasks%203-27-18.png)