# Changelog

## [1.0.3](https://github.com/sablierapp/sablier-caddy-plugin/compare/v1.0.2...v1.0.3) (2026-12-24)


### Bug Fixes

* cancel the call to Sablier when the client goes away ([#63](https://github.com/sablierapp/sablier-caddy-plugin/issues/63)) ([7de618d](https://github.com/sablierapp/sablier-caddy-plugin/commit/7de618dec3abff7856b080248d0a1b8bbe090f26))
* forward Sablier's status code while the session is not ready ([#61](https://github.com/sablierapp/sablier-caddy-plugin/issues/61)) ([eaaa558](https://github.com/sablierapp/sablier-caddy-plugin/commit/eaaa5581557e0b96b260e3ad39db25b7e76a51bd))
* hand Sablier call failures to Caddy's error handling ([#64](https://github.com/sablierapp/sablier-caddy-plugin/issues/64)) ([1b56e9a](https://github.com/sablierapp/sablier-caddy-plugin/commit/1b56e9a10d24c07936c1bc0a2566466df9fd7163))
* prevent browsers and proxies from caching the waiting page ([#62](https://github.com/sablierapp/sablier-caddy-plugin/issues/62)) ([0284f81](https://github.com/sablierapp/sablier-caddy-plugin/commit/0284f818592212f64bb9d2a5ee49936d672f2020))


### Documentation

* remove the retired Go Report Card badge ([#74](https://github.com/sablierapp/sablier-caddy-plugin/issues/74)) ([d6eea7a](https://github.com/sablierapp/sablier-caddy-plugin/commit/d6eea7a0cbe371d35562d29636979b3fb01ac09c))


### Code Refactoring

* build Sablier requests with the Sablier Go client ([#60](https://github.com/sablierapp/sablier-caddy-plugin/issues/60)) ([7bb6f6b](https://github.com/sablierapp/sablier-caddy-plugin/commit/7bb6f6b7b4fa18dcff0468c565e1d08afa37985f))


### Chores

* **deps:** bump actions/checkout from 6.0.2 to 7.0.0 ([#46](https://github.com/sablierapp/sablier-caddy-plugin/issues/46)) ([4ee8a7e](https://github.com/sablierapp/sablier-caddy-plugin/commit/4ee8a7e1a567ab42f922af3b4d60518de1a9d773))
* **deps:** bump actions/checkout from 7.0.0 to 7.0.1 ([#53](https://github.com/sablierapp/sablier-caddy-plugin/issues/53)) ([492fdd5](https://github.com/sablierapp/sablier-caddy-plugin/commit/492fdd5124ed832fa5e43de7e3a27be2a0a57a98))
* **deps:** bump actions/create-github-app-token from 3.0.0 to 3.2.0 ([#40](https://github.com/sablierapp/sablier-caddy-plugin/issues/40)) ([1c4349e](https://github.com/sablierapp/sablier-caddy-plugin/commit/1c4349e2ba3603bc0f045e5af256da6201b647f4))
* **deps:** bump actions/create-github-app-token from 3.2.0 to 3.3.0 ([#58](https://github.com/sablierapp/sablier-caddy-plugin/issues/58)) ([f81f94d](https://github.com/sablierapp/sablier-caddy-plugin/commit/f81f94dd7dcc6d72190d5307114c70de149ea8e1))
* **deps:** bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([#70](https://github.com/sablierapp/sablier-caddy-plugin/issues/70)) ([5e48432](https://github.com/sablierapp/sablier-caddy-plugin/commit/5e484323714649b97b5631918253f1d599230de7))
* **deps:** bump actions/setup-go from 6.4.0 to 6.5.0 ([#48](https://github.com/sablierapp/sablier-caddy-plugin/issues/48)) ([dc53a4c](https://github.com/sablierapp/sablier-caddy-plugin/commit/dc53a4c93a422df568ef36e19326c7558201dc63))
* **deps:** bump actions/setup-go from 6.5.0 to 7.0.0 ([#52](https://github.com/sablierapp/sablier-caddy-plugin/issues/52)) ([3e59cae](https://github.com/sablierapp/sablier-caddy-plugin/commit/3e59caefeddbeb5c1e1ec9d18091b525512b20cd))
* **deps:** bump actions/setup-go from 7.0.0 to 7.1.0 ([#69](https://github.com/sablierapp/sablier-caddy-plugin/issues/69)) ([546bb88](https://github.com/sablierapp/sablier-caddy-plugin/commit/546bb88b32dd6f4f67bf83d2b161e7affc3cd560))
* **deps:** bump caddy from 2.11.2 to 2.11.4 ([#44](https://github.com/sablierapp/sablier-caddy-plugin/issues/44)) ([a76e630](https://github.com/sablierapp/sablier-caddy-plugin/commit/a76e6301c538f891a9e96771359826ef3cdd6ce3))
* **deps:** bump caddy from 2.11.4 to 2.11.7 ([#56](https://github.com/sablierapp/sablier-caddy-plugin/issues/56)) ([7446359](https://github.com/sablierapp/sablier-caddy-plugin/commit/7446359834bb26d1b44f39710795da8456b2bd02))
* **deps:** bump caddy from 2.11.6-builder to 2.11.7-builder ([#59](https://github.com/sablierapp/sablier-caddy-plugin/issues/59)) ([8d01044](https://github.com/sablierapp/sablier-caddy-plugin/commit/8d010442628cd943dc81100d31a94518ba6ffd57))
* **deps:** bump caddy from 2.11.7 to 2.11.9 ([#67](https://github.com/sablierapp/sablier-caddy-plugin/issues/67)) ([561fed2](https://github.com/sablierapp/sablier-caddy-plugin/commit/561fed2d9d8bacfc3d51336577ca78ba31e193c6))
* **deps:** bump github.com/caddyserver/caddy/v2 from 2.11.2 to 2.11.4 ([#45](https://github.com/sablierapp/sablier-caddy-plugin/issues/45)) ([9378db4](https://github.com/sablierapp/sablier-caddy-plugin/commit/9378db48e2b1adf9117d4d06a731b792d728c001))
* **deps:** bump github.com/caddyserver/caddy/v2 from 2.11.4 to 2.11.7 ([#57](https://github.com/sablierapp/sablier-caddy-plugin/issues/57)) ([cd5c1b0](https://github.com/sablierapp/sablier-caddy-plugin/commit/cd5c1b0d5ac1d0f0a68ef58016939740bf9df2fa))
* **deps:** bump github.com/caddyserver/caddy/v2 from 2.11.7 to 2.11.9 ([#68](https://github.com/sablierapp/sablier-caddy-plugin/issues/68)) ([032a3b3](https://github.com/sablierapp/sablier-caddy-plugin/commit/032a3b334f67815d5b8937d5bd8a2944d7f98a2d))
* **deps:** bump golangci/golangci-lint-action from 9.2.0 to 9.3.0 ([#47](https://github.com/sablierapp/sablier-caddy-plugin/issues/47)) ([680aac3](https://github.com/sablierapp/sablier-caddy-plugin/commit/680aac384d2586ee2e4ae5bbb515dcb1887bda19))
* **deps:** bump googleapis/release-please-action from 4.4.0 to 5.0.0 ([#36](https://github.com/sablierapp/sablier-caddy-plugin/issues/36)) ([c3f95ad](https://github.com/sablierapp/sablier-caddy-plugin/commit/c3f95ad96d928ffdd9bca892ad802f09d2ae2418))
* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.3 ([#72](https://github.com/sablierapp/sablier-caddy-plugin/issues/72)) ([96ef1ec](https://github.com/sablierapp/sablier-caddy-plugin/commit/96ef1ecb2fdfcf473b61771c1180049f504bdcbb))

## [1.0.2](https://github.com/sablierapp/sablier-caddy-plugin/compare/v1.0.1...v1.0.2) (2026-04-02)


### Bug Fixes

* expand Caddy placeholders in names and group at request time ([#33](https://github.com/sablierapp/sablier-caddy-plugin/issues/33)) ([2ebf92e](https://github.com/sablierapp/sablier-caddy-plugin/commit/2ebf92e5c39dfc74fc74947eb3d5806510cbc844))


### Documentation

* add caddy docker proxy example ([#24](https://github.com/sablierapp/sablier-caddy-plugin/issues/24)) ([f054328](https://github.com/sablierapp/sablier-caddy-plugin/commit/f0543281cdac468bf9ae57d60835191b82e17d41))
* fix example syntax ([#13](https://github.com/sablierapp/sablier-caddy-plugin/issues/13)) ([def8d76](https://github.com/sablierapp/sablier-caddy-plugin/commit/def8d76ccdfd9048131663ec4ea515d603f3303c))


### Chores

* **deps:** bump actions/checkout from 5.0.0 to 6.0.0 ([#17](https://github.com/sablierapp/sablier-caddy-plugin/issues/17)) ([968f5ec](https://github.com/sablierapp/sablier-caddy-plugin/commit/968f5ec16888a626b075cd675c57ea39ce32eb8b))
* **deps:** bump actions/checkout from 6.0.0 to 6.0.1 ([#19](https://github.com/sablierapp/sablier-caddy-plugin/issues/19)) ([16ab7f8](https://github.com/sablierapp/sablier-caddy-plugin/commit/16ab7f8761cc2af846663b219e2ff79579f741e5))
* **deps:** bump actions/checkout from 6.0.1 to 6.0.2 ([#23](https://github.com/sablierapp/sablier-caddy-plugin/issues/23)) ([c4f4844](https://github.com/sablierapp/sablier-caddy-plugin/commit/c4f48440516dff34247c1ed89dd2864064a34c29))
* **deps:** bump actions/create-github-app-token from 2.1.4 to 2.2.0 ([#15](https://github.com/sablierapp/sablier-caddy-plugin/issues/15)) ([4c06e7c](https://github.com/sablierapp/sablier-caddy-plugin/commit/4c06e7c53369f23d953604a20d7d802c897b844a))
* **deps:** bump actions/create-github-app-token from 2.2.0 to 2.2.1 ([#21](https://github.com/sablierapp/sablier-caddy-plugin/issues/21)) ([1e58a94](https://github.com/sablierapp/sablier-caddy-plugin/commit/1e58a9458bc34bf6190f318e4ba1144e8221325e))
* **deps:** bump actions/create-github-app-token from 2.2.1 to 3.0.0 ([#30](https://github.com/sablierapp/sablier-caddy-plugin/issues/30)) ([301f4b8](https://github.com/sablierapp/sablier-caddy-plugin/commit/301f4b8585c37fcfb927bde07809ebdbd67bce32))
* **deps:** bump actions/setup-go from 6.0.0 to 6.1.0 ([#16](https://github.com/sablierapp/sablier-caddy-plugin/issues/16)) ([645d091](https://github.com/sablierapp/sablier-caddy-plugin/commit/645d0916a7a9ab6f19b07a48de0bcf1768fd0d1a))
* **deps:** bump actions/setup-go from 6.1.0 to 6.2.0 ([#22](https://github.com/sablierapp/sablier-caddy-plugin/issues/22)) ([90106bd](https://github.com/sablierapp/sablier-caddy-plugin/commit/90106bd956b1d7701389748e1cf802db0a08ee0f))
* **deps:** bump actions/setup-go from 6.2.0 to 6.4.0 ([#31](https://github.com/sablierapp/sablier-caddy-plugin/issues/31)) ([dc3f3dc](https://github.com/sablierapp/sablier-caddy-plugin/commit/dc3f3dc35fe68a4017c5565fdef4245e88c06179))
* **deps:** bump caddy from 2.10.2 to 2.11.2 ([#28](https://github.com/sablierapp/sablier-caddy-plugin/issues/28)) ([f4f0cc2](https://github.com/sablierapp/sablier-caddy-plugin/commit/f4f0cc2da6dc65722dfef8db911132036beb3c34))
* **deps:** bump github.com/caddyserver/caddy/v2 from 2.10.2 to 2.11.1 ([#25](https://github.com/sablierapp/sablier-caddy-plugin/issues/25)) ([d034b80](https://github.com/sablierapp/sablier-caddy-plugin/commit/d034b8050c64a69d3e4c4dc6de71442aee804e7f))
* **deps:** bump github.com/caddyserver/caddy/v2 from 2.11.1 to 2.11.2 ([#29](https://github.com/sablierapp/sablier-caddy-plugin/issues/29)) ([344882a](https://github.com/sablierapp/sablier-caddy-plugin/commit/344882a438cfc06b7835502f2986d670643fdd4a))
* **deps:** bump golangci/golangci-lint-action from 9.0.0 to 9.1.0 ([#18](https://github.com/sablierapp/sablier-caddy-plugin/issues/18)) ([c317dd7](https://github.com/sablierapp/sablier-caddy-plugin/commit/c317dd758fe5c7ca9c9b64107da0616e31490e2e))
* **deps:** bump golangci/golangci-lint-action from 9.1.0 to 9.2.0 ([#20](https://github.com/sablierapp/sablier-caddy-plugin/issues/20)) ([7720570](https://github.com/sablierapp/sablier-caddy-plugin/commit/7720570f63e3cd4727551774d8493c0f1f11b229))

## [1.0.1](https://github.com/sablierapp/sablier-caddy-plugin/compare/v1.0.0...v1.0.1) (2025-11-09)


### Bug Fixes

* add golanglint ci ([#7](https://github.com/sablierapp/sablier-caddy-plugin/issues/7)) ([352f12c](https://github.com/sablierapp/sablier-caddy-plugin/commit/352f12cfc39e47b4b1d1ee17019b389f42e62fcd))


### Documentation

* add AGPLv3 license ([5999633](https://github.com/sablierapp/sablier-caddy-plugin/commit/5999633c279a5aaadeb87ab41d3b1bddd0301cb4))
* add code of conduct ([e3b4108](https://github.com/sablierapp/sablier-caddy-plugin/commit/e3b4108986a34920cdf6659d122e82d782c0857c))
* add discord server ([b3fc671](https://github.com/sablierapp/sablier-caddy-plugin/commit/b3fc671725426096fc2a5ac75398cf7c083a7f32))
* add docker example ([7c18b5f](https://github.com/sablierapp/sablier-caddy-plugin/commit/7c18b5f1986d20bc43354177d09226594170abe5))
* fix golangci-lint installation dead link ([3651a50](https://github.com/sablierapp/sablier-caddy-plugin/commit/3651a503bfa4efda448656794bc79f56db27a326))
* update README.md ([1b3b13d](https://github.com/sablierapp/sablier-caddy-plugin/commit/1b3b13dcf917127690143727b509e7a7043ef53a))


### Tests

* remove e2e folder ([56f0255](https://github.com/sablierapp/sablier-caddy-plugin/commit/56f025531673642a2084083c13d941659cdf40b6))


### Chores

* add .gitattributes ([6b9e9b0](https://github.com/sablierapp/sablier-caddy-plugin/commit/6b9e9b08ccfd90a10a1f786894c8490509a7e4bb))
* add CODEOWNERS file ([#3](https://github.com/sablierapp/sablier-caddy-plugin/issues/3)) ([ce29d54](https://github.com/sablierapp/sablier-caddy-plugin/commit/ce29d54946f7529cdd45aa55a4b03190fdf369fc))
* add dependabot.yml ([#4](https://github.com/sablierapp/sablier-caddy-plugin/issues/4)) ([6a2b1c6](https://github.com/sablierapp/sablier-caddy-plugin/commit/6a2b1c62c51ef169bda618e7608e614008cd9d02))
* **deps:** bump github.com/caddyserver/caddy/v2 from 2.10.0 to 2.10.2 ([#5](https://github.com/sablierapp/sablier-caddy-plugin/issues/5)) ([a0a27a8](https://github.com/sablierapp/sablier-caddy-plugin/commit/a0a27a89541fbb3586a0e5ab2d5860ff0abbc21e))
* fix release-please manifest ([b87e888](https://github.com/sablierapp/sablier-caddy-plugin/commit/b87e888a2ce4d9b5a5b03dcaef2597fe81cf0e5f))
