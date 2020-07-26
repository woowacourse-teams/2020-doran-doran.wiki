[1. 카카오 지도 API 사용하기](https://github.com/woowacourse-teams/2020-doran-doran/wiki/Vue-Custom-Plugin%EC%9D%84-%ED%86%B5%ED%95%B4-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EC%A7%80%EB%8F%84-API-%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0/_edit#%EC%B9%B4%EC%B9%B4%EC%98%A4-%EC%A7%80%EB%8F%84-api-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)  
[2. Vue Custom Plugin 도입하기](https://github.com/woowacourse-teams/2020-doran-doran/wiki/Vue-Custom-Plugin%EC%9D%84-%ED%86%B5%ED%95%B4-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EC%A7%80%EB%8F%84-API-%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0/_edit#%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8-%EB%8F%84%EC%9E%85%ED%95%98%EA%B8%B0)  
[3. 개선점 생각해보기](https://github.com/woowacourse-teams/2020-doran-doran/wiki/Vue-Custom-Plugin%EC%9D%84-%ED%86%B5%ED%95%B4-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EC%A7%80%EB%8F%84-API-%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0/_edit#%EB%81%9D)

## 카카오 지도 API 사용하기

우리는 카카오 지도 API를 사용하기로 했습니다.

[공식 홈페이지](https://apis.map.kakao.com/)에서 회원가입도 하고 APP KEY도 발급받았습니다. 이제 script 태그를 추가해 `kakao.maps`를 사용하기만 하면 됩니다.

```html
<head>
  ...
  <script src="http://dapi.kakao.com/v2/maps/sdk.js?autoload=false&appkey=YOUR_APPKEY"></script>
</head>
...
<script>
  const map = document.querySelector("#map");
  const options = {
    center: new kakao.LatLng(33.450701, 126.570667),
    level: 2,
  };
  new kakao.maps.Map(map, options);
</script>
...
```
(우리가 원하는 결과물)

위와 같이 script 태그를 `index.html` 파일에 정적으로 추가하기에는 APP KEY 노출의 위험이 있습니다. 물론 서비스 화면에서 개발자 도구를 통해 확인하는 것은 막을 수 없지만, 그렇다고 APP KEY를 github 저장소에 그대로 올릴 수는 없는 노릇이었습니다. 별도의 파일에서 APP KEY를 관리하고 export를 통해서 APP KEY 변수를 주입해야 합니다.

하지만 html 내부에서는 script 태그의 src 속성 내에 변숫값을 주입할 수 없었습니다. ~~html은 프로그래밍 언어가 아니니까요.~~ 헤더를 동적으로 추가할 필요성이 생겼습니다.

```jsx
// in Map.vue
<template>
  <VContainer ref="map" fluid fill-height />
</template>

<script>
import { KAKAO_MAP_APP_KEY } from "../secure/appkey";

export default {
  mounted() {
    // (1)
    /* global kakao */
    const script = document.createElement("script");
    script.src =
      "http://dapi.kakao.com/v2/maps/sdk.js?autoload=false&appkey=" +
      KAKAO_MAP_APP_KEY;
    document.head.appendChild(script); 

    // (2)
    const options = {
      center: new kakao.LatLng(33.450701, 126.570667),
      level: 2,
    };
    this.map = new kakao.Map(this.$refs.map, options); 
  },
};
</script>
```

(1) 카카오 지도 API를 사용할 Map 컴포넌트가 추가될 때 script 태그를 동적으로 생성하고 `appendChild`를 통해 헤더에 추가하도록 했습니다.

별도로 생성한 `secure` 폴더를 `.gitIgnore` 파일에 추가하고 `appkey.js`에서 export를 통해 `KAKAO_MAP_APP_KEY`를 사용할 수 있도록 했습니다.  
이제 APP KEY에 대한 최소한의 보안을 갖췄습니다.

추가된 script 태그를 바탕으로 kakao 객체를 사용할 수 있을 것입니다.

(2) [카카오 맵 API 공식 문서](https://apis.map.kakao.com/web/guide/)를 바탕으로 미리 생성한 DOM 객체에 지도를 그립시다.  
  
<br>  
  
여기서 또 다른 문제가 발생합니다. 바로 javascript의 비동기적 특성 때문입니다.

기본적으로 javascript는 제어할 수 없는 작업이 실행될 때, 작업의 완료 됨과 상관없이 다음 작업을 실행합니다.  
안타깝게도, 동적 생성된 태그의 추가 역시 javascript 내에서는 제어할 수 없는 영역입니다.

위의 코드를 다시 보면, 헤더를 추가하고 바로 kakao 객체를 이용해 DOM 객체에 지도를 주입합니다.  
하지만 kakao 객체를 호출할 때, 헤더에 script 태그가 추가되었는지는 알 수 없습니다. 동적으로 생성된 헤더가 추가되었는지 확인하는 과정이 필요해졌습니다.

```jsx
// in script of Map.vue
export default {
  data() {
    return {
      kakao: null,
    };
  },
  mounted() {
    /* global kakao */
    const script = document.createElement("script");
    script.src =
      "http://dapi.kakao.com/v2/maps/sdk.js?autoload=false&appkey=" +
      KAKAO_MAP_APP_KEY;
    // (2)
    script.onload = () => { 
      this.kakao = kakao.maps;
      this.kakao.load(this.initMap);
    };
    document.head.appendChild(script);
  },
  methods: {
    // (1)
    initMap() { 
      const options = {
        center: new this.kakao.LatLng(33.450701, 126.570667),
        level: 2,
      };
      new this.kakao.Map(this.$refs.map, options);
    },
  },
};
```

약간의 변화가 생겼습니다. 

(1) `initMap()` 메소드를 별도로 분리해 원할 때 호출할 수 있게 되었습니다.

(2) `script.onload`를 통해서 script 태그가 로드 되었을 때 메소드를 호출할 수 있습니다. 이제는 태그가 추가되기 전에 kakao 객체를 호출할 일이 없어졌습니다.

서버를 실행하고 페이지를 로드하면 문제없이 지도가 출력됩니다.

<br>

하지만 이 상태라면 API의 다른 기능들을 사용할수록 Map 컴포넌트는 무거워질 것입니다.  
다른 컴포넌트에서 kakao 객체를 사용하려 한다면 만들어진 객체를 전달해야 하는 번거로움이 생깁니다.

썩 좋아 보이진 않습니다. 조치가 필요합니다.

## 플러그인 도입하기

앞선 과정에서 두 가지 문제점을 발견했습니다.

1. Map 컴포넌트의 비대화
2. kakao 객체의 전역적 사용의 어려움

지금 당장은 큰 문제가 아니지만, 언젠간 반드시 맞닥뜨려야 하는 문제입니다. 코드가 작성될수록 리팩토링 비용은 커질 것입니다.

API 사용에 대해서, 지금 기반을 다져놓는다면 앞으로의 작업이 편해질 것입니다.

<br>

플러그인은 vue 프로젝트의 main.js에서 `Vue.use(pluginName)`을 선언해 사용합니다.

이를 통해 프로젝트 내 모든 .vue파일에서 별도의 import 없이 플러그인의 내부 기능들을 사용할 수 있습니다.

이는 Map 컴포넌트에서 API 관련 **메소드들을 분리**함과 동시에 해당 메소드들을 **전역적으로 사용**할 수 있게 해줄 것입니다.

플러그인 작성을 통해 두 가지 문제가 한 번에 해결될 것 같습니다. 

<br>

[Vue 공식 문서](https://kr.vuejs.org/v2/guide/plugins.html#%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)와 함께 플러그인을 작성해 봅시다. 아래는 팀에서 작성한 커스텀 플러그인의 기본 메소드들입니다.

```jsx
// in plugins/kakao-map.js
const KakaoMap = {
  // (1)
  install(Vue) {
    // (2)
    const script = document.createElement("script");
    script.src = API_BASE_URL.KAKAO_MAP + KAKAO_MAP_APP_KEY;
    document.head.appendChild(script);

    // (3)
    /* global kakao */
    const loadApi = new Promise((resolve) => {
      script.onload = () => kakao.maps.load(resolve);
    }); 

    // (4)
    Vue.prototype.$drawMap = async (mapContainer) => {
      // (5)
      await loadApi;
      const options = {
        center: new this.kakao.LatLng(33.450701, 126.570667),
        level: 2,
      };
      this.map = new kakao.maps.Map(mapContainer, options);
    }; 
  },
};

export default KakaoMap;
```

(1) `KakaoMap` 객체를 플러그인으로 사용할 수 있도록 install 속성을 주입합니다. 이제 `Vue.use`로 호출 시 내부 메소드들을 인식하고 Vue에서 처리합니다.

(2) 기존의 컴포넌트 mounted 시의 코드와 크게 다르지 않습니다. script 태그를 동적으로 생성하고 헤더에 추가합니다.

(3) `loadApi`를 Promise 객체로 선언했습니다. 함수가 아닌 객체로 선언된 Promise는 선언과 동시에 실행됩니다. 이제 플러그인 설치 시 `loadApi`가 실행됩니다. 덤으로 `script.onload`의 완료 여부를 파악하기 한결 쉬워졌습니다.

(4) `$drawMap` 메소드를 Vue의 프로토타입으로 등록합니다. `Vue.use`를 했다면 .vue 파일에서 `this.$drawMap`의 형식으로 호출할 수 있습니다.

(5) `script.onload` 즉, 헤더에 동적으로 생성된 script 태그의 추가가 완료될 때까지 함수의 실행을 잠시 멈춥니다. `loadApi`의 호출이 완료된 이후에 인자로 전달받은 DOM 객체에 지도를 그려냅니다.

이제 플러그인을 호출하면 지도를 그릴 준비가 완료됩니다.  
main.js에서 `Vue.use(KakaoMap);`을 호출한 뒤에 Map 컴포넌트에서 `this.$drawMap`을 사용합니다.  
지도가 원활하게 출력됩니다!

추가되는 KakaoMap Plugin의 사용법은 [관련 글](https://github.com/woowacourse-teams/2020-doran-doran/wiki/KakaoMap-plugin-%EC%82%AC%EC%9A%A9%EB%B2%95)에서 볼 수 있습니다.

---

## 끝?

아직 몇 가지 개선점이 남아있습니다.

1. 플러그인 메소드의 객체화  
`this.$drawMap`을 통해서 메소드를 호출할 수 있지만, 여러 플러그인이 늘어날수록 메소드의 출처가 불분명해질 수 있습니다. 객체를 통해서 메소드를 호출할 수 있을 겁니다.
2. 플러그인 전용 컴포넌트 제작  
현재는 플러그인과 별개로 Map 컴포넌트를 구현하여 플러그인 메소드를 호출하고 있습니다. Vue의 플러그인은 `router-link`, `router-view`와 같이 플러그인에 종속되는 컴포넌트를 함께 관리할 수 있습니다. 이는 플러그인과 컴포넌트의 응집도를 더 높이고 프로젝트와의 결합도를 조금이나마 낮춰줄 수 있습니다.
3. `mixin`, `directive`의 활용  
[Vue 공식 홈페이지](https://kr.vuejs.org/v2/guide/plugins.html#%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)에서는  플러그인 작성 시 prototype 외에도 여러 방식의 설정법을 제시하고 있습니다.  
이를 통해서 호출 옵션을 통해 컴포넌트 생성의 세분화, 생성된 컴포넌트의 사용자 정의 디렉티브 적용 등을 고려해볼 수 있습니다.