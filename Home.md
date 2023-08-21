
# Frontend (정웅, 가은)

### ✅ 랜딩페이지
Navigation Bar / Main Banner 
+ "Get started" 버튼 혹은 "Login" 버튼을 클릭 시, '/login' 경로로 이동
+ 개발에 사용된 기술들을 설명, 공식 웹사이트로의 링크를 통해 추가 정보 확인 가능

#### 💻 code

<details>
<summary>routes/+page.svelte</summary>

<https://github.com/korone00/xsearch/blob/main/frontend/src/routes/%2Bpage.svelte>

</details> 

#### 📸 What it looks like

<details>
<summary>Landingpage</summary>
![image](https://github.com/parkjungwoong34/old/assets/122510627/57c17941-b255-40a1-be7b-b21b95cac16f)

</details> 

### ✅ 로그인

+ api.post()함수로 인증을 위한 POST 요청,auth/login 엔드포인트로 id와 password를 보내고, 응답 대기
+ 로그인 성공시, 세션 변수에 JWT(액세스 토큰)를 설정, 로그인 사용자를 인증된 상태로 유지
+ 로그인 후 /home 페이지로 리다이렉트, 사용자를 메인 페이지로 이동

#### 💻 code
<details>
<summary> routes/(auth)/login/+page.server.ts </summary>    

```javascript
import { type Actions, fail, redirect } from '@sveltejs/kit';
import { Logger } from 'tslog';
import * as api from '../../../lib/api';
const logger = new Logger({ name: 'login' });

export const load = async ({}) => {
	logger.debug(`load START`);
	logger.debug(`load END`);
};

export const actions: Actions = {
	login: async ({ request, locals, cookies }) => {
		const data = await request.formData();
		logger.debug(`actions login START`);
		const body = await api.post(
			'auth/login',
			{
				id: data.get('id'),
				password: data.get('password')
			},
			''
		);
		logger.debug(body);
		if (body.status == 403) {
			const message = body.response.message;
			logger.debug(message);
			return fail(body.status, { message, incorrect: true });
		}

		await locals.session.set({
			jwt: body.accessToken
		});

		throw redirect(302, '/home'); // main으로 redirect
	}
}satisfies Actions;

```
</details>

<details>
<summary>routes/(auth)/login/+page.svelte.ts</summary>

<https://github.com/korone00/xsearch/blob/main/frontend/src/routes/(auth)/login/%2Bpage.svelte>

</details>

#### 📷 View
<details>
<summary>image</summary>
![image](https://github.com/korone00/xsearch/assets/122510627/df600ec2-6c15-4015-b2b0-8de67fe142b2)

</details>
