# Changelog

## [2.0.1](https://github.com/Azure/osdu-spi-indexer/compare/v2.0.0...v2.0.1) (2027-01-01)


### 🐛 Bug Fixes

* **deps:** Update security dependency updates ([4d047fe](https://github.com/Azure/osdu-spi-indexer/commit/4d047fe370f8d4f25629d575076ab2956a26bcc3))
* **deps:** Update security dependency updates ([026e9e4](https://github.com/Azure/osdu-spi-indexer/commit/026e9e45d6858b82ac7e37954ab93465d21dea60))
* Sync upstream changes from 4d047fe3 ([d872230](https://github.com/Azure/osdu-spi-indexer/commit/d872230e7fcdfbf9ed973be4cc2e5ee6f222771f))
* Sync upstream changes from 4d5b35df ([569473b](https://github.com/Azure/osdu-spi-indexer/commit/569473b67376c8b73f2315277365ac0acb382932))


### 🔧 Miscellaneous

* Generate filtered upstream tree ([3adfa9b](https://github.com/Azure/osdu-spi-indexer/commit/3adfa9b440d92e65160467643e48fb6192a2b331))
* Generate filtered upstream tree ([a2a343e](https://github.com/Azure/osdu-spi-indexer/commit/a2a343ee2b59679ecf7ebe44a2c9c5e2ae407758))
* **notice:** Refresh NOTICE from Component Governance ([3a0a259](https://github.com/Azure/osdu-spi-indexer/commit/3a0a2598931b3089e128edd10abec41f1b7b50c7))
* **notice:** Refresh NOTICE from Component Governance ([acfb315](https://github.com/Azure/osdu-spi-indexer/commit/acfb315dd09569c00bda9c1e02d4276dd31e8343))
* Sync template updates ([e41cd09](https://github.com/Azure/osdu-spi-indexer/commit/e41cd0995b7ac06affc3d49958c037a9204ad98f))
* Sync template updates ([12a9ace](https://github.com/Azure/osdu-spi-indexer/commit/12a9ace141a34313289bb7cc6dd6c5de75913a24))
* Sync template updates ([288353f](https://github.com/Azure/osdu-spi-indexer/commit/288353f88e02391921f35435dc7fbb7a73727028))
* Sync template updates ([f9973f8](https://github.com/Azure/osdu-spi-indexer/commit/f9973f877156f8b83c3248b028305dab7ece0451))
* **template-sync:** Sync template updates (updated 2026-12-13) ([829bfc9](https://github.com/Azure/osdu-spi-indexer/commit/829bfc9296ee2dbb8d3574fad7f16d0bbd3d5e1f))
* **template-sync:** Sync template updates (updated 2026-12-18) ([4c93707](https://github.com/Azure/osdu-spi-indexer/commit/4c9370739b56ef4421e0929ad99a9431a154f202))
* **template-sync:** Sync template updates (updated 2026-12-21) ([c41da5e](https://github.com/Azure/osdu-spi-indexer/commit/c41da5e6e9ac81a10606f367b2e23220d33231fc))
* **template-sync:** Sync template updates (updated 2026-12-29) ([ad769dc](https://github.com/Azure/osdu-spi-indexer/commit/ad769dce9f760c2bcacfa91d63e068561a0be1a6))


### ♻️ Code Refactoring

* **sonar:** Resolve 4 new-code High maintainability findings in indexer-core ([c31a008](https://github.com/Azure/osdu-spi-indexer/commit/c31a0083c79f7d2c88458c6e03db176ce378468a))


### 🧪 Tests

* **sonar:** Cover handler-method and argument validation in GlobalExceptionMapperCoreTest ([e373e6f](https://github.com/Azure/osdu-spi-indexer/commit/e373e6f75e573bdbf94bb37a0d7cd9de2376550d))
* **sonar:** Use real MethodParameter in GlobalExceptionMapperCoreTest ([2b34fc7](https://github.com/Azure/osdu-spi-indexer/commit/2b34fc7a93b5f9a1cc2ee0a5f73384f1105ca566))


### ⚙️ Continuous Integration

* **sonar:** Enforce SonarCloud quality gate on merge requests ([3766aac](https://github.com/Azure/osdu-spi-indexer/commit/3766aac0541e04efccadb6e33cf162aecd0fa05d))
* **sonar:** Enforce SonarCloud quality gate on merge requests ([8f9eaf3](https://github.com/Azure/osdu-spi-indexer/commit/8f9eaf33abae8e9af38b27fe5a700e008b067f15))

## [2.0.0](https://github.com/Azure/osdu-spi-indexer/compare/v1.4.0...v2.0.0) (2026-12-01)


### ✨ Features

* **chart:** Add chart-owned HTTPRoute, remove VirtualService ([a9de453](https://github.com/Azure/osdu-spi-indexer/commit/a9de45373f26b838473bcb1742a29156258897f7))
* **chart:** Add chart-owned HTTPRoute, remove VirtualService ([6adaa63](https://github.com/Azure/osdu-spi-indexer/commit/6adaa63ebbc2bf60e4e093297ccaec838afbe142)), closes [#438](https://github.com/Azure/osdu-spi-indexer/issues/438)
* Sync upstream changes from a9de4537 ([370d8e3](https://github.com/Azure/osdu-spi-indexer/commit/370d8e31234165ab80741d133b7014301d5ffd47))


### 🐛 Bug Fixes

* [Venus] Remove IBM provider code and CI/CD from Indexer ([#422](https://github.com/Azure/osdu-spi-indexer/issues/422)) ([98424c8](https://github.com/Azure/osdu-spi-indexer/commit/98424c82729c6cd37e3f6144bff2c35a431fda18))
* [Venus] Verify the deployed revision in Indexer acceptance tests ([#417](https://github.com/Azure/osdu-spi-indexer/issues/417)) ([6f736fa](https://github.com/Azure/osdu-spi-indexer/commit/6f736fa33a3170af30a306da1d9b296cc0df6367))
* **azure:** Stop excluding security autoconfiguration ([703d180](https://github.com/Azure/osdu-spi-indexer/commit/703d18003dfbc89a758efaf9f0822ed42d9b7e16))
* Cache collaboration feature flag per message ([be00f77](https://github.com/Azure/osdu-spi-indexer/commit/be00f772f6a38ad4fa55bb20416699a346d438c7))
* Default ActiveProcessorCount=8 and remove the unused collaborations toggle ([77999bf](https://github.com/Azure/osdu-spi-indexer/commit/77999bfc94c7c0a4655d17e949b2385272186af2))
* Default ActiveProcessorCount=8 for the core-plus chart ([cbb5e4e](https://github.com/Azure/osdu-spi-indexer/commit/cbb5e4e5c3faff28e8f5819481a7387ad35bccb3))
* **indexer:** Copy the constant_keyword mapping instead of mutating the shared one ([06a4f4c](https://github.com/Azure/osdu-spi-indexer/commit/06a4f4c940b8b15c48df17b4457955f5cb62241f))
* **indexer:** Copy the constant_keyword mapping instead of mutating the shared one ([52f6fae](https://github.com/Azure/osdu-spi-indexer/commit/52f6faeb0b2fe0300630753d0222537148eee5f0))
* Set CODEOWNERS owner to @Azure/osdu-spi ([31c924f](https://github.com/Azure/osdu-spi-indexer/commit/31c924f420110fcfac7a0064a36b8bb4909d223d))
* Set CODEOWNERS owner to @Azure/osdu-spi ([2ba5152](https://github.com/Azure/osdu-spi-indexer/commit/2ba51523467f365c3fce88e6b398ecfdf19a55c8))
* Set RabbitMQ worker default and cache collaboration flag ([e810ce3](https://github.com/Azure/osdu-spi-indexer/commit/e810ce3810cf92a1b840af8ac970e342c9ae5846))
* Sync upstream changes from 06a4f4c9 ([70b080c](https://github.com/Azure/osdu-spi-indexer/commit/70b080cdd0e6c473231bd2ccf742b0b93fc391dc))
* Sync upstream changes from 18297efa ([4bb6be9](https://github.com/Azure/osdu-spi-indexer/commit/4bb6be9e0ca76943da088dfa2fb318ae57f1dc10))
* Sync upstream changes from 7e2ec02b ([c1283f7](https://github.com/Azure/osdu-spi-indexer/commit/c1283f783f047a8578409d67108c91898efa7501))
* Sync upstream changes from 9903843b ([594aaa6](https://github.com/Azure/osdu-spi-indexer/commit/594aaa68c1fa128a14936f2d212c6bcbd68db37a))
* Sync upstream changes from b2b099d2 ([a7286da](https://github.com/Azure/osdu-spi-indexer/commit/a7286daa16160f1cbacb364d1b21dd4f7a197716))
* Sync upstream changes from be3667b9 ([f673b56](https://github.com/Azure/osdu-spi-indexer/commit/f673b56d77a92099e76d3ee822e7d32e87e60038))
* Sync upstream changes from cfac4eba ([c4d2393](https://github.com/Azure/osdu-spi-indexer/commit/c4d239381559cc7cf7282abad7a931193ca24fa1))


### 📚 Documentation

* Note 2.0.0 version alignment in README ([7f908cd](https://github.com/Azure/osdu-spi-indexer/commit/7f908cd9804e746c95128a1f827cf10366cdd534))
* Note 2.0.0 version alignment in README ([aac15af](https://github.com/Azure/osdu-spi-indexer/commit/aac15affed5dd89c12039a175255679c2686564f))


### 🔧 Miscellaneous

* Declare component governance inputs ([deede9b](https://github.com/Azure/osdu-spi-indexer/commit/deede9b8f3e907f3a7de803ba37c7907ff866950))
* Declare component governance inputs ([805ebec](https://github.com/Azure/osdu-spi-indexer/commit/805ebec4a7e777eec4730172909fe3f2ba015a51))
* Generate filtered upstream tree ([c2eef96](https://github.com/Azure/osdu-spi-indexer/commit/c2eef96bb5cd4e65dfb0d937df64be3e5a32dba8))
* Generate filtered upstream tree ([e4bfb84](https://github.com/Azure/osdu-spi-indexer/commit/e4bfb841a1f60e89493c2f3333b8305d0147b19e))
* Generate filtered upstream tree ([2fff227](https://github.com/Azure/osdu-spi-indexer/commit/2fff2279d297ed3e06885b4b46dca53bf045ca73))
* Generate filtered upstream tree ([d71094c](https://github.com/Azure/osdu-spi-indexer/commit/d71094cb554553d53ba7a233f034b512496c17c6))
* Generate filtered upstream tree ([6a195ae](https://github.com/Azure/osdu-spi-indexer/commit/6a195aedcb3e2f286490fd7de2e221372947870f))
* Generate filtered upstream tree ([4af75b4](https://github.com/Azure/osdu-spi-indexer/commit/4af75b4c939218524793f185535cf066efc6ae89))
* Generate filtered upstream tree ([98a33df](https://github.com/Azure/osdu-spi-indexer/commit/98a33dfea070aa02d762cbee559e4903e9a9d411))
* Generate filtered upstream tree ([7c1108a](https://github.com/Azure/osdu-spi-indexer/commit/7c1108a1e8313f05e76d8814180dadc357a0bc9f))
* **notice:** Refresh NOTICE from Component Governance ([eab378d](https://github.com/Azure/osdu-spi-indexer/commit/eab378d495274a4e108a21ad77d5d978c5e9563f))
* **notice:** Refresh NOTICE from Component Governance ([4771b8b](https://github.com/Azure/osdu-spi-indexer/commit/4771b8b823daa9b5a9eca39164a51525c3c76e7c))
* Remove Azure provider and Azure CI/CD ([be3667b](https://github.com/Azure/osdu-spi-indexer/commit/be3667b9be6fd96d9b886edfe3952cbfc12fcbd8))
* Remove Azure provider and Azure CI/CD ([34629c2](https://github.com/Azure/osdu-spi-indexer/commit/34629c2a54182497db1251d121475f909a0dac6b))
* Remove unused collaborations toggle config ([0f51a29](https://github.com/Azure/osdu-spi-indexer/commit/0f51a29ece8999d6796437a175277461b946b4d8))
* **spi:** Source elasticsearch host and port from forwards ([298fc00](https://github.com/Azure/osdu-spi-indexer/commit/298fc00725baaa808291624fa947cf8a63322e15))
* **spi:** Source elasticsearch host and port from forwards ([f61dde2](https://github.com/Azure/osdu-spi-indexer/commit/f61dde266e8c0781538a0198d40afb89a44f0126))
* Stamp fork-owned pom versions ([fa2683d](https://github.com/Azure/osdu-spi-indexer/commit/fa2683d2021f6d6555ade0dac362fa5d58e8b5f6))
* Sync template updates ([4ba3297](https://github.com/Azure/osdu-spi-indexer/commit/4ba3297494288529760785234917704ebb80d09e))
* Sync template updates ([e1d14f9](https://github.com/Azure/osdu-spi-indexer/commit/e1d14f9269247604756ad5f90ccd6f0e82bb8aa1))
* Sync template updates ([c44127e](https://github.com/Azure/osdu-spi-indexer/commit/c44127e5db7997fd6006eb94b103f5fb6a6ffa90))
* Sync template updates ([f128c2f](https://github.com/Azure/osdu-spi-indexer/commit/f128c2f200e7efa64d035c03db1c1e75357548d4))
* Sync template updates ([4b09d88](https://github.com/Azure/osdu-spi-indexer/commit/4b09d8891034cad414d8e212fa14aaef5ef1eb1b))
* Sync template updates ([db41eee](https://github.com/Azure/osdu-spi-indexer/commit/db41eee5da0dbc9349114f901117f7abcef0448c))
* Sync template updates ([bc3d115](https://github.com/Azure/osdu-spi-indexer/commit/bc3d1157d6d0740df4e1b615b33ec8f0a64f862d))
* Sync template updates ([553c35b](https://github.com/Azure/osdu-spi-indexer/commit/553c35b2f186096836407986d2e17261386ee894))
* Sync template updates ([3d3ea02](https://github.com/Azure/osdu-spi-indexer/commit/3d3ea023d5bab3614320841568cd178b980ae9f2))
* Sync template updates ([f8c402f](https://github.com/Azure/osdu-spi-indexer/commit/f8c402fc7dab2f83afe3719402fd4b4e55e3a3f8))
* Sync template updates ([d32b0a0](https://github.com/Azure/osdu-spi-indexer/commit/d32b0a067715c1e2ccb0d99ca3415cf23c3a7789))
* Sync template updates ([3e7be92](https://github.com/Azure/osdu-spi-indexer/commit/3e7be92499037661c4ffc61802fa5298a02b482c))
* Sync template updates ([d73ebe3](https://github.com/Azure/osdu-spi-indexer/commit/d73ebe310553a2eebbdab93200d780f33beaf613))
* Sync template updates ([ae2625d](https://github.com/Azure/osdu-spi-indexer/commit/ae2625db183fe0163119c47c5aa8e9c436db61f2))
* Sync template updates ([7fcc0cf](https://github.com/Azure/osdu-spi-indexer/commit/7fcc0cf062bcb2c78bb2b028cfa5bd47b3aa1400))
* Sync template updates ([e515a7a](https://github.com/Azure/osdu-spi-indexer/commit/e515a7a47ad34af4bdff18c67a3865151996a8ca))
* Sync template updates ([b285c11](https://github.com/Azure/osdu-spi-indexer/commit/b285c112bd47fcb43f7091d0ab810e78c9831670))
* **template-sync:** Sync template updates (updated 2026-10-22) ([efc9be0](https://github.com/Azure/osdu-spi-indexer/commit/efc9be0b070a9da212f43665aa57782f5e38be42))
* **template-sync:** Sync template updates (updated 2026-10-27) ([07b215c](https://github.com/Azure/osdu-spi-indexer/commit/07b215c5022bc330b65693adf6367f83981f1f49))
* **template-sync:** Sync template updates (updated 2026-10-31) ([64402b5](https://github.com/Azure/osdu-spi-indexer/commit/64402b59cf9627251428a6799a559d9d407458db))
* **template-sync:** Sync template updates (updated 2026-11-04) ([3a3e573](https://github.com/Azure/osdu-spi-indexer/commit/3a3e573443601617805dc0ed31de34c822f3ca22))
* **template-sync:** Sync template updates (updated 2026-11-16) ([1f5f38c](https://github.com/Azure/osdu-spi-indexer/commit/1f5f38cd5c1aff6a0344fded9dcb4c66698f0e4a))
* **template-sync:** Sync template updates 2026-10-27 ([f130049](https://github.com/Azure/osdu-spi-indexer/commit/f13004986c630fec9540a84857de7061329e592e))
* **template-sync:** Sync template updates 2026-11-01 ([8d9b70e](https://github.com/Azure/osdu-spi-indexer/commit/8d9b70e147981b377667644a51914f8318ea8962))
* **template-sync:** Sync template updates 2026-11-01 ([78bb7eb](https://github.com/Azure/osdu-spi-indexer/commit/78bb7eb7c2feeb63897388dbea9f7e7fb6dae40b))
* **template-sync:** Sync template updates 2026-11-02 ([ad450fe](https://github.com/Azure/osdu-spi-indexer/commit/ad450feaa9504733cf77c797165b25930908ee26))
* **template-sync:** Sync template updates 2026-11-02 ([1531f7c](https://github.com/Azure/osdu-spi-indexer/commit/1531f7cf90e4b1903316222fbb143ee4ea675e11))
* **template-sync:** Sync template updates 2026-11-05 ([44a736a](https://github.com/Azure/osdu-spi-indexer/commit/44a736a2c9662ba50e226c0c7a2a74811b27565b))
* **template-sync:** Sync template updates 2026-11-06 ([a224903](https://github.com/Azure/osdu-spi-indexer/commit/a224903caa79db67ccf9667f2163db38499ad7b9))
* **template-sync:** Sync template updates 2026-11-17 ([d52f418](https://github.com/Azure/osdu-spi-indexer/commit/d52f4182239186526a663a7c18d27b157192c2a3))
* **template-sync:** Sync template updates 2026-11-24 ([df2e6c0](https://github.com/Azure/osdu-spi-indexer/commit/df2e6c08dd02295df9f9c4f916478134f0e5c41a))
* **template-sync:** Sync template updates 2026-11-25 ([0c45164](https://github.com/Azure/osdu-spi-indexer/commit/0c45164b4efa9a8cdb70f34c42c28dd12bc449a9))
* **template-sync:** Sync template updates 2026-11-27 ([2f2d1fa](https://github.com/Azure/osdu-spi-indexer/commit/2f2d1fa11babd9dba0c7c2b2fb60bba8391c7401))
* **template-sync:** Sync template updates 2026-11-30 ([99c921e](https://github.com/Azure/osdu-spi-indexer/commit/99c921e15f4a0e6e095194a074955dc335615512))
* Update NOTICE ([0430ebf](https://github.com/Azure/osdu-spi-indexer/commit/0430ebf0fb9b110a24fb0fa7e001a22ead3d1064))
* Update NOTICE from fossa-check-notice ([6ae1d90](https://github.com/Azure/osdu-spi-indexer/commit/6ae1d90647a9f8ea50dce5c55fa66397ba5db7c3))
* **upstream-filter:** Keep schemathesis-tests in top-level filter ([fc74a60](https://github.com/Azure/osdu-spi-indexer/commit/fc74a601e67f8a49aec0eaffb2ffda3b164e9ce0))
* **upstream:** Keep schemathesis-tests in upstream filter ([ea009cb](https://github.com/Azure/osdu-spi-indexer/commit/ea009cbb4e29f39e288d44823834ee14f6b64177))


### 🔨 Build System

* **deps:** Bump core-lib-azure to 4.0.0 in indexer-azure ([bbcbb5a](https://github.com/Azure/osdu-spi-indexer/commit/bbcbb5af9d9db75a49e639d944f0050f14a3f215))
* **deps:** Bump core-lib-azure to 4.0.0 in indexer-azure ([0dc919c](https://github.com/Azure/osdu-spi-indexer/commit/0dc919cadc675626dcb0ddddb7ed53487a2ff869))
* **deps:** Bump io.netty:netty-all from 4.1.140.Final to 4.1.141.Final in /testing/indexer-test-azure ([30f5836](https://github.com/Azure/osdu-spi-indexer/commit/30f5836b0df891b47215829580e3402dd0757eef))
* **deps:** Bump io.netty:netty-all in /testing/indexer-test-azure ([fd45e22](https://github.com/Azure/osdu-spi-indexer/commit/fd45e2276d71ca912bac0a42b9cee53bf9b8ceba))
* **deps:** Bump io.netty:netty-transport ([29930cd](https://github.com/Azure/osdu-spi-indexer/commit/29930cd45fe6cb682b39038f7e0f54c55c2863c9))
* **deps:** Bump io.netty:netty-transport from 4.1.140.Final to 4.1.141.Final in /testing/indexer-test-azure ([6e0c180](https://github.com/Azure/osdu-spi-indexer/commit/6e0c1800df038a8942eb4893539a6f885ed2d2d5))
* **deps:** Bump netty to 4.1.140.Final and guava to 33.7.2 ([6eec7d4](https://github.com/Azure/osdu-spi-indexer/commit/6eec7d4d32343a362bff8c201c29482921c80846))
* **deps:** Bump netty to 4.1.140.Final and guava to 33.7.2 ([ee66a48](https://github.com/Azure/osdu-spi-indexer/commit/ee66a48f9a315838f1dd0dd3c2c1dbdc1bdd9e4a))
* **deps:** Upgrade core-lib-azure to 5.0.0 for indexer-azure ([2d9c4ba](https://github.com/Azure/osdu-spi-indexer/commit/2d9c4ba7e678800c1728111634bc61f6fd8f2eb3))


### ⚙️ Continuous Integration

* **spi:** Declare acceptance and integration suites ([4f3d205](https://github.com/Azure/osdu-spi-indexer/commit/4f3d205dd44e41284f7e76cdb7162ebab6e4759d))
* **spi:** Declare acceptance and integration test suites ([f3030be](https://github.com/Azure/osdu-spi-indexer/commit/f3030bea74ae3660a557f1d1f6e8c73019035c19))
* **spi:** Forward elasticsearch to indexer test suites ([956f96a](https://github.com/Azure/osdu-spi-indexer/commit/956f96ac20e6835b33ba1fdf6c1c6c246ea434bd))
* **spi:** Skip RunCollaborationTest in acceptance suite ([b0aa54f](https://github.com/Azure/osdu-spi-indexer/commit/b0aa54f6db162acfe75ce0e77b47d3595e45bdc5))

## [1.4.0](https://github.com/Azure/osdu-spi-indexer/compare/v1.3.0...v1.4.0) (2026-10-14)


### ✨ Features

* Initial code ([65a1bd6](https://github.com/Azure/osdu-spi-indexer/commit/65a1bd6f34a87abc5e55123e82d6fa2a31e7a387))


### 🐛 Bug Fixes

* Aws build command ([48de2b9](https://github.com/Azure/osdu-spi-indexer/commit/48de2b9ead9bd0f80a0bdd1d76a98400ec7672c5))
* **azure:** Netty-bom before core-lib-azure (lettuce 7.5.2 NoClassDefFoundError) ([b99fc2b](https://github.com/Azure/osdu-spi-indexer/commit/b99fc2b9d8f5132d91c83fe10b6b18729f32f192))
* **azure:** Netty-bom before core-lib-azure (lettuce 7.5.2 NoClassDefFoundError) ([36ffdc5](https://github.com/Azure/osdu-spi-indexer/commit/36ffdc50ad0a0050209331e2adc9585814edd9ee))
* Bump netty to 4.2.18.Final ([f98e86d](https://github.com/Azure/osdu-spi-indexer/commit/f98e86df538f273236d0e725aeb173e5bb8617c2))
* Bump netty to 4.2.18.Final ([f3692dd](https://github.com/Azure/osdu-spi-indexer/commit/f3692dd5755d372f212f5089de0b93c318149f6f))
* Catch SchemaProcessingException directly to prevent poison message loop ([436ef2c](https://github.com/Azure/osdu-spi-indexer/commit/436ef2c39b241b7180c7957173371cbe8e613acc))
* Catch SchemaProcessingException directly to prevent poison message loop ([271e0ae](https://github.com/Azure/osdu-spi-indexer/commit/271e0ae7f5e2c843f4e7f3020c7d4849a6a5ac87))
* Cve and spring boot version bump ([0e5edca](https://github.com/Azure/osdu-spi-indexer/commit/0e5edcaec48feec5c47485eceb5baa5f02ddabdd))
* Cve and spring boot version bump ([ee20e10](https://github.com/Azure/osdu-spi-indexer/commit/ee20e102ac9464d67ef97f670436f11c1cfa4543))
* **cve:** Remediate HIGH/CRITICAL deps + pom cleanup ([45e63d2](https://github.com/Azure/osdu-spi-indexer/commit/45e63d2301d5ec3af0c56dd32b0dbce5631d4d09))
* **cve:** Remediate HIGH/CRITICAL deps + pom cleanup ([606e1ab](https://github.com/Azure/osdu-spi-indexer/commit/606e1ab223f22c27c2d9b5bcb1e09fb3976d20f1))
* Disable bagOfWords to complement mapBooleanToString for Azure in M25 ([03a02d4](https://github.com/Azure/osdu-spi-indexer/commit/03a02d48b91eb95706b65b598759ae030bced790))
* Disable bagOfWords to complement mapBooleanToString for Azure in M25 ([aed6f55](https://github.com/Azure/osdu-spi-indexer/commit/aed6f55ce54abf3ca5d4890ba89573cfa0417b94))
* Enabling mapping boolean to string fix for AWS ([0826dce](https://github.com/Azure/osdu-spi-indexer/commit/0826dce9f5cd7f487becbc2c12ef8dd1c045145a))
* Enabling mapping boolean to string fix for AWS ([0c37fc9](https://github.com/Azure/osdu-spi-indexer/commit/0c37fc9b5fb01fb808d2fc5cc17b0683c161f06e))
* Geospatial validation bug ([e7bd69d](https://github.com/Azure/osdu-spi-indexer/commit/e7bd69d4428f5042859b7e795bffe7ceae61d79d))
* Geospatial validation bug ([e110ce6](https://github.com/Azure/osdu-spi-indexer/commit/e110ce6b137e12b5b66aa4b7ffe53a2091d9f039))
* **indexer:** Recreate deleted index on wrapped mapping 404 ([b7d6d6b](https://github.com/Azure/osdu-spi-indexer/commit/b7d6d6bc69c5384c9a68ebf1d3e12fc5a8c2536a))
* **indexer:** Recreate stale index-exists cache on index_not_found ([a081e8b](https://github.com/Azure/osdu-spi-indexer/commit/a081e8b8afd59a2523eed17dcbe5e7b768e82a2a))
* **indexer:** Self-heal the index-exists cache when an index is deleted mid-flight ([3451db1](https://github.com/Azure/osdu-spi-indexer/commit/3451db1ab09d2e29e808580773b3c47bf6195dd5))
* **indexer:** Strip collaboration namespace from bulk item record ids ([7f0b14b](https://github.com/Azure/osdu-spi-indexer/commit/7f0b14b4b0c1bfc56008d3e4600f35743f28c2a4))
* Poll query result count in indexer step methods to eliminate single-shot flakiness ([e17032f](https://github.com/Azure/osdu-spi-indexer/commit/e17032f3810cbb1909464920114f5ba6acc20bc3))
* Poll query result count in indexer step methods to eliminate single-shot flakiness ([12b6b69](https://github.com/Azure/osdu-spi-indexer/commit/12b6b69ea1e632c8b13350ec6a6a883e456eb4dd))
* Removed unused comments per sonarqube ([c101014](https://github.com/Azure/osdu-spi-indexer/commit/c10101407863772db56a90f58aece0f4d0553cc9))
* Removed unused comments per sonarqube ([f3af12f](https://github.com/Azure/osdu-spi-indexer/commit/f3af12fc2643b99ab2a3542a21148623c88da7cc))
* Removing core profile from aws build command ([c9cd398](https://github.com/Azure/osdu-spi-indexer/commit/c9cd39897ec46bbe4a07057844458d1f4894b24c))
* Spring cves ([e711e2d](https://github.com/Azure/osdu-spi-indexer/commit/e711e2dd340df34a0c78de51e03a2c0c088a11e8))
* Spring cves ([62e5ef4](https://github.com/Azure/osdu-spi-indexer/commit/62e5ef46bb225b613ad2850772f19e7cfff583e0))
* **test:** Add junit-vintage-engine for JUnit 4 test discovery ([a8d26b0](https://github.com/Azure/osdu-spi-indexer/commit/a8d26b021dc5e57f0a4047dbe2ba95409da1668f))
* **test:** Add junit-vintage-engine for JUnit 4 test discovery ([f27b0c9](https://github.com/Azure/osdu-spi-indexer/commit/f27b0c90ff7799b7df27e09060d7b6143633e99f))
* Thread Exhaustion and ES Connection Errors by using request-scoped ElasticSearch client ([2864971](https://github.com/Azure/osdu-spi-indexer/commit/28649712497257875a3683e00449fbd823e71da3))
* Tomcat-core CVE ([682533a](https://github.com/Azure/osdu-spi-indexer/commit/682533a1c4825645ddc4a9fcfed893b66ae134e3))
* Tomcat-core CVE ([1dfd49b](https://github.com/Azure/osdu-spi-indexer/commit/1dfd49bd33d003024450cedbbc133e4a0ed8d2b6))
* Tomcat-core security-crypto json-smart netty-common ([220cb5f](https://github.com/Azure/osdu-spi-indexer/commit/220cb5f5787c751e7e5283376a2f109af4add0c1))
* Tomcat-core security-crypto json-smart netty-common ([9698e2b](https://github.com/Azure/osdu-spi-indexer/commit/9698e2bdd2a49eecb55abb11764c10c66bb020ca))
* Unique legal-tag names in parallel indexer tests ([bb34a83](https://github.com/Azure/osdu-spi-indexer/commit/bb34a8308f10c3759a166cf56bbb579a0e4c6756))
* Unique legal-tag names in parallel indexer tests ([1cae375](https://github.com/Azure/osdu-spi-indexer/commit/1cae3754ff1486098eca06006160b68d02102fc0))


### 📚 Documentation

* Fill in root README for Indexer and drop provider README ([ec1d050](https://github.com/Azure/osdu-spi-indexer/commit/ec1d050597a8ca7255f0caad02e38cca3f83a7bd))
* Root README in the standard SPI service format ([f93e5fb](https://github.com/Azure/osdu-spi-indexer/commit/f93e5fb57bc046a6ed2bcd32fed4cf6ee8c48fb1))


### 🔧 Miscellaneous

* **azure:** Add Apache 2.0 license header to RedisConfigTest ([5db75c1](https://github.com/Azure/osdu-spi-indexer/commit/5db75c18dadb948f06b8d1e3c61989d9b9aa13ef))
* **ci:** Remove IBM jobs from pipeline ([c85543d](https://github.com/Azure/osdu-spi-indexer/commit/c85543d43139b359f4c0d545d8b2798b5dcb29b4))
* **ci:** Remove IBM jobs from pipeline ([e47892e](https://github.com/Azure/osdu-spi-indexer/commit/e47892eefdf3155279d71dd6afd1d6979af6606a))
* Complete repository initialization ([8a36933](https://github.com/Azure/osdu-spi-indexer/commit/8a36933c73b73c72b7d5a6b57c9582a5311cdb84))
* Copy configuration and workflows from main branch ([c281f17](https://github.com/Azure/osdu-spi-indexer/commit/c281f17063e433d63648d19d50a9de2c02c0bd16))
* Defaulting collaboration ff to true to avoid compatibility issues ([e4703dc](https://github.com/Azure/osdu-spi-indexer/commit/e4703dc24c4d00eb31b4b45f8581b17c10b02c1b))
* Defaulting collaboration ff to true to avoid compatibility issues ([9ce4828](https://github.com/Azure/osdu-spi-indexer/commit/9ce48282321561fdd30a5a462e79e5cb21796d4b))
* Deleting aws helm chart ([359b741](https://github.com/Azure/osdu-spi-indexer/commit/359b741c71e88c541d8db53198ba1290056f2a65))
* Deleting aws helm chart ([f96a0e1](https://github.com/Azure/osdu-spi-indexer/commit/f96a0e1b62df629dc1ad4949c9780c79d84a863b))
* Fixing sonar issues ([3f6e169](https://github.com/Azure/osdu-spi-indexer/commit/3f6e16981bd7dc94135709848444c4ad0ea044ff))
* Fixing sonar issues ([03202b2](https://github.com/Azure/osdu-spi-indexer/commit/03202b21540d7289d0e781ee234b42b07a4e65d6))
* Generate filtered upstream tree ([3ec8dfc](https://github.com/Azure/osdu-spi-indexer/commit/3ec8dfcce52157b312bf469856663090ee84cf9d))
* License headers for the release review ([3c88def](https://github.com/Azure/osdu-spi-indexer/commit/3c88def798a0773b0ab312c369a8e71316d4071b))
* Remove AWS provider and AWS CI/CD ([916fedf](https://github.com/Azure/osdu-spi-indexer/commit/916fedf5424987e5a6008ad932993e14a6faca0d))
* Remove AWS provider and AWS CI/CD ([5b4f11e](https://github.com/Azure/osdu-spi-indexer/commit/5b4f11e2e3bfb021928f379059971d7ec2ef4b3a))
* Removing helm copy from aws buildspec ([c012554](https://github.com/Azure/osdu-spi-indexer/commit/c012554dcfb522ec2640d4f0cb89c8e27dbafb45))
* Seed fork-owned azure trees ([a5dc487](https://github.com/Azure/osdu-spi-indexer/commit/a5dc4872b0b6fa8beabdfbe541593811f9a1d871))
* **spi:** Add service descriptor for indexer ([90e050d](https://github.com/Azure/osdu-spi-indexer/commit/90e050d92d20d780048b855d22c96ed9bacaa0ed))
* **spi:** Add service descriptor for indexer ([1d89284](https://github.com/Azure/osdu-spi-indexer/commit/1d89284418f7706ceed0f2cd49ec93e57c3cc00e))
* Sync template updates ([0ad8105](https://github.com/Azure/osdu-spi-indexer/commit/0ad81057de029d7acda9bb797dc89c88f4475527))
* Sync template updates ([6524bef](https://github.com/Azure/osdu-spi-indexer/commit/6524bef22fc6d7c37c45381ec653fd948e9036f4))
* **template-sync:** Sync template updates 2026-10-13 ([40c2f2f](https://github.com/Azure/osdu-spi-indexer/commit/40c2f2ffc286004af201fcc6cdf3bab15c0696c1))
* **template-sync:** Sync template updates 2026-10-14 ([a24611f](https://github.com/Azure/osdu-spi-indexer/commit/a24611f903c87721fed85a57d39124503a66d4e9))


### ♻️ Code Refactoring

* **audit:** Encapsulate audit roles and request context in logging layer ([4a2bd12](https://github.com/Azure/osdu-spi-indexer/commit/4a2bd12e73f914460c93aade608287d16e42e2ce))
* **audit:** Encapsulate audit roles and request context in logging layer ([0354264](https://github.com/Azure/osdu-spi-indexer/commit/0354264e0e57237d9673aedf6854fd782d05a8a9))
* **indexer:** Extract index creation decision into helper methods ([beab206](https://github.com/Azure/osdu-spi-indexer/commit/beab2061f21556f4ef7b63d89140b8e1083072c3))


### 🔨 Build System

* **deps:** Bump netty, log4j, slf4j in indexer-test-azure ([413dde1](https://github.com/Azure/osdu-spi-indexer/commit/413dde153f479001600ecfea471955e18a210872))
* **deps:** Bump netty, log4j, slf4j in indexer-test-azure ([d4f0014](https://github.com/Azure/osdu-spi-indexer/commit/d4f0014b8b1cbef637a2bb38bb297c560ccbd06d))
