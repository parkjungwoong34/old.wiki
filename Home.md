# Frontend (정웅, 가은)

### ✅ 랜딩페이지
Navigation Bar / Main Banner 
+ "Get started" 버튼 혹은 "Login" 버튼을 클릭 시, '/login' 경로로 이동
+ 
+ 로그인 후 /home 페이지로 리다이렉트, 사용자를 메인 페이지로 이동

💻 code

<details>
<summary>routes/+page.svelte</summary>

</details> 

📸 What it looks like

<details>
<summary>Landingpage</summary>

</details> 

### ✅ 로그인

+ api.post()를 사용하여 인증을 위한 POST 요청,auth/login 엔드포인트로 아이디와 패스워드를 보내고, 응답 대기
+ 로그인 성공시, 세션(session) 변수에 JWT(액세스 토큰)를 설정, 로그인 사용자를 인증된 상태로 유지
+ 로그인 후 /home 페이지로 리다이렉트, 사용자를 메인 페이지로 이동

💻 code
<details>
<summary>routes/login/+page.svelte</summary>

'''javascript
<Card class="px-6 mt-10 sm:mx-auto sm:w-full sm:max-w-sm">
		<form use:enhance class="space-y-5" action="?/login" method="POST">
			<div>
				<Label for="id" class="mb-2.5 text-sky-600 font-semibold">Your id</Label>
				<Input id="id" name="id" type="text" placeholder="Your id here" size="md" />
			</div>
			<div class="mt-7">
				<button
					type="submit"
					class="flex w-full justify-center rounded-md px-3 py-1.5 text-sm font-semibold bg-gradient-to-r to-emerald-600 from-sky-400 leading-6 text-white shadow-sm hover:text-sky-200 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600"
					>Sign in</button
				>
			</div>
			{#if form?.incorrect}<p class="error text-red-500">{form.message}</p>{/if}
		</form>

		<div class="mt-5 text-center text-sm">
			<a href="#" class="font-semibold text-sky-600 hover:text-sky-200">Forgot password?</a>
		</div>
		<p class="mt-5 text-center text-sm text-gray-500">
			Not a member?
			<a href="/register" class="font-semibold leading-6 text-sky-600 hover:text-sky-200"
				>Sign up in 1 minute!</a
			>
		</p>
	</Card>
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



