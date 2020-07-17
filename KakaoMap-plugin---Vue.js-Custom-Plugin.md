## 플러그인 사용하기

```javascript
// in main.js
import KakaoMap from "./plugins/kakao-map";

Vue.ues(KakaoMap);

// 플러그인 메소드를 사용할 곳
this.$~~
```

### $drawMap(mapContainer)

- 카카오 지도를 화면에 표시합니다.
플러그인 내에서 사용될 map 객체를 생성합니다.
- 매개변수로는 지도가 담길 div가 필요합니다.
- 지도가 그려지기 전에 다른 코드가 실행되는 것을 막기 위해 `async / await` 방식을 사용하길 권장합니다.

### $getCurrentLocation()

- 사용자의 현재 위치를 불러옵니다.
`Object {  latitude: Type.Number, longitude: Type.Number }` 를 반환합니다.
- 내부에서 `Promise`객체의 결과값을 반환하기 때문에 `async / await` 방식을 사용하길 권장합니다.

### $setLocation(location)

- 현재 지도의 위치를 변경합니다. (지도의 중심 위치가 변경됩니다.)
- 매개변수로 `Object {  latitude: Type.Number, longitude: Type.Number }` 를 필요로 합니다.

### $setCurrentLocationMarker(currentLocation)

- 현재 위치에 커스텀된 마커를 생성합니다.
- 매개변수로 `Object {  latitude: Type.Number, longitude: Type.Number }` 를 필요로 합니다.
  
<br>

## 새로운 메소드 만들기

```javascript
// in KAKAOMAP.install of kakao-map.js
const privateMethod = () => {
    /* logic */
}

Vue.prototype.$myMethod = (parameter) => {
    privateMethod();
    /* logic */
}
```