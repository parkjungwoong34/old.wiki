# Frontend (정웅, 가은)

### ✅ 랜딩페이지
Navigation Bar / Main Banner 
+ "Get started" 버튼 혹은 "Login" 버튼을 클릭 시, '/login' 경로로 이동
+ 
+

💻 code

<details>
<summary>routes/+page.svelte</summary>

'''html
<nav id="header" class="w-full z-30 top-0 text-white fixed bg-white shadow-sm">
		<div
			class="w-full container mx-auto flex flex-wrap items-center justify-between mt-0 px-2 py-2 lg:py-3"
		>
			<div class="pl-4 flex items-center text-black">
				<FooterBrand href="#" src="/xsearchlogo.png" alt="Xsearch Logo" />
				<a class="no-underline hover:no-underline font-bold text-2xl lg:text-3xl" href="/">
					<path d="M13 8V0L8.11 5.87 3 12h4v8L17 8h-4z" />
					Xsearch
				</a>
			</div>
			<div class="hidden w-full md:block md:w-auto" id="navbar-default">
				<div class="flex md:order-2">
					<button
						type="button"
						class="text-white bg-black hover:bg-white hover:text-black focus:ring-4 focus:outline-none focus:ring-blue-300 font-large font-bold rounded-lg text-sm px-4 py-2 text-center mr-2 md:mr-5"
						><a href="/login">Login</a></button
					>
				</div>
			</div>
		</div>
	</nav>
	'''

</details> 

📸 What it looks like

<details>
<summary>Landingpage</summary>
![image](https://github.com/parkjungwoong34/old/assets/122510627/57c17941-b255-40a1-be7b-b21b95cac16f)

</details> 

### ✅ 로그인

+ api.post()를 사용하여 인증을 위한 POST 요청,auth/login 엔드포인트로 아이디와 패스워드를 보내고, 응답 대기
+ 로그인 성공시, 세션(session) 변수에 JWT(액세스 토큰)를 설정, 로그인 사용자를 인증된 상태로 유지
+ 로그인 후 /home 페이지로 리다이렉트, 사용자를 메인 페이지로 이동

💻 code
<details>
<summary>routes/login/+page.svelte</summary>

'''ja
	
'''
</details> 

<details>
<summary> routes/login/+page.server.ts </summary>    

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


## 📷 View
<details>
<summary>image</summary>
![image](https://github.com/korone00/xsearch/assets/122510627/df600ec2-6c15-4015-b2b0-8de67fe142b2)



</details>

<details>
<summary>routes/search/+page.server.ts</summary>


</details>

