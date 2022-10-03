Readme markdown introduce# 

## beautify 

https://shields.io/
选择动态生成

data type 选择 json 
label 选择数据牌左侧你想展示的东西，比如我想展示的是 GitHub stars
dataurl 填上具体的url 这里用的是github的第三方api: https://api.github.com/repos/BestLmc/baozupo 
query 填写dataurl返回的数据,这里选择github项目的star数： $.stargazers_count
color  填写一个十六进制的颜色代码,这里选择黑色：000000
prefix 前缀
suffix 后缀  





## github api
github api: https://api.github.com//

`
{
	"current_user_url": "https://api.github.com/user",
	"current_user_authorizations_html_url": "https://github.com/settings/connections/applications{/client_id}",
	"authorizations_url": "https://api.github.com/authorizations",
	"code_search_url": "https://api.github.com/search/code?q={query}{&page,per_page,sort,order}",
	"commit_search_url": "https://api.github.com/search/commits?q={query}{&page,per_page,sort,order}",
	"emails_url": "https://api.github.com/user/emails",
	"emojis_url": "https://api.github.com/emojis",
	"events_url": "https://api.github.com/events",
	"feeds_url": "https://api.github.com/feeds",
	"followers_url": "https://api.github.com/user/followers",
	"following_url": "https://api.github.com/user/following{/target}",
	"gists_url": "https://api.github.com/gists{/gist_id}",
	"hub_url": "https://api.github.com/hub",
	"issue_search_url": "https://api.github.com/search/issues?q={query}{&page,per_page,sort,order}",
	"issues_url": "https://api.github.com/issues",
	"keys_url": "https://api.github.com/user/keys",
	"label_search_url": "https://api.github.com/search/labels?q={query}&repository_id={repository_id}{&page,per_page}",
	"notifications_url": "https://api.github.com/notifications",
	"organization_url": "https://api.github.com/orgs/{org}",
	"organization_repositories_url": "https://api.github.com/orgs/{org}/repos{?type,page,per_page,sort}",
	"organization_teams_url": "https://api.github.com/orgs/{org}/teams",
	"public_gists_url": "https://api.github.com/gists/public",
	"rate_limit_url": "https://api.github.com/rate_limit",
	"repository_url": "https://api.github.com/repos/{owner}/{repo}",
	"repository_search_url": "https://api.github.com/search/repositories?q={query}{&page,per_page,sort,order}",
	"current_user_repositories_url": "https://api.github.com/user/repos{?type,page,per_page,sort}",
	"starred_url": "https://api.github.com/user/starred{/owner}{/repo}",
	"starred_gists_url": "https://api.github.com/gists/starred",
	"topic_search_url": "https://api.github.com/search/topics?q={query}{&page,per_page}",
	"user_url": "https://api.github.com/users/{user}",
	"user_organizations_url": "https://api.github.com/user/orgs",
	"user_repositories_url": "https://api.github.com/users/{user}/repos{?type,page,per_page,sort}",
	"user_search_url": "https://api.github.com/search/users?q={query}{&page,per_page,sort,order}"
}
`

github repository api: https://api.github.com/repos/BestLmc/baozupo

response:

`{
	"id": 542057193,
	"node_id": "R_kgDOIE8i6Q",
	"name": "baozupo",
	"full_name": "BestLmc/baozupo",
	"private": false,
	"owner": {
		"login": "BestLmc",
		"id": 34178847,
		"node_id": "MDQ6VXNlcjM0MTc4ODQ3",
		"avatar_url": "https://avatars.githubusercontent.com/u/34178847?v=4",
		"gravatar_id": "",
		"url": "https://api.github.com/users/BestLmc",
		"html_url": "https://github.com/BestLmc",
		"followers_url": "https://api.github.com/users/BestLmc/followers",
		"following_url": "https://api.github.com/users/BestLmc/following{/other_user}",
		"gists_url": "https://api.github.com/users/BestLmc/gists{/gist_id}",
		"starred_url": "https://api.github.com/users/BestLmc/starred{/owner}{/repo}",
		"subscriptions_url": "https://api.github.com/users/BestLmc/subscriptions",
		"organizations_url": "https://api.github.com/users/BestLmc/orgs",
		"repos_url": "https://api.github.com/users/BestLmc/repos",
		"events_url": "https://api.github.com/users/BestLmc/events{/privacy}",
		"received_events_url": "https://api.github.com/users/BestLmc/received_events",
		"type": "User",
		"site_admin": false
	},
	"html_url": "https://github.com/BestLmc/baozupo",
	"description": "租房管理系统",
	"fork": false,
	"url": "https://api.github.com/repos/BestLmc/baozupo",
	"forks_url": "https://api.github.com/repos/BestLmc/baozupo/forks",
	"keys_url": "https://api.github.com/repos/BestLmc/baozupo/keys{/key_id}",
	"collaborators_url": "https://api.github.com/repos/BestLmc/baozupo/collaborators{/collaborator}",
	"teams_url": "https://api.github.com/repos/BestLmc/baozupo/teams",
	"hooks_url": "https://api.github.com/repos/BestLmc/baozupo/hooks",
	"issue_events_url": "https://api.github.com/repos/BestLmc/baozupo/issues/events{/number}",
	"events_url": "https://api.github.com/repos/BestLmc/baozupo/events",
	"assignees_url": "https://api.github.com/repos/BestLmc/baozupo/assignees{/user}",
	"branches_url": "https://api.github.com/repos/BestLmc/baozupo/branches{/branch}",
	"tags_url": "https://api.github.com/repos/BestLmc/baozupo/tags",
	"blobs_url": "https://api.github.com/repos/BestLmc/baozupo/git/blobs{/sha}",
	"git_tags_url": "https://api.github.com/repos/BestLmc/baozupo/git/tags{/sha}",
	"git_refs_url": "https://api.github.com/repos/BestLmc/baozupo/git/refs{/sha}",
	"trees_url": "https://api.github.com/repos/BestLmc/baozupo/git/trees{/sha}",
	"statuses_url": "https://api.github.com/repos/BestLmc/baozupo/statuses/{sha}",
	"languages_url": "https://api.github.com/repos/BestLmc/baozupo/languages",
	"stargazers_url": "https://api.github.com/repos/BestLmc/baozupo/stargazers",
	"contributors_url": "https://api.github.com/repos/BestLmc/baozupo/contributors",
	"subscribers_url": "https://api.github.com/repos/BestLmc/baozupo/subscribers",
	"subscription_url": "https://api.github.com/repos/BestLmc/baozupo/subscription",
	"commits_url": "https://api.github.com/repos/BestLmc/baozupo/commits{/sha}",
	"git_commits_url": "https://api.github.com/repos/BestLmc/baozupo/git/commits{/sha}",
	"comments_url": "https://api.github.com/repos/BestLmc/baozupo/comments{/number}",
	"issue_comment_url": "https://api.github.com/repos/BestLmc/baozupo/issues/comments{/number}",
	"contents_url": "https://api.github.com/repos/BestLmc/baozupo/contents/{+path}",
	"compare_url": "https://api.github.com/repos/BestLmc/baozupo/compare/{base}...{head}",
	"merges_url": "https://api.github.com/repos/BestLmc/baozupo/merges",
	"archive_url": "https://api.github.com/repos/BestLmc/baozupo/{archive_format}{/ref}",
	"downloads_url": "https://api.github.com/repos/BestLmc/baozupo/downloads",
	"issues_url": "https://api.github.com/repos/BestLmc/baozupo/issues{/number}",
	"pulls_url": "https://api.github.com/repos/BestLmc/baozupo/pulls{/number}",
	"milestones_url": "https://api.github.com/repos/BestLmc/baozupo/milestones{/number}",
	"notifications_url": "https://api.github.com/repos/BestLmc/baozupo/notifications{?since,all,participating}",
	"labels_url": "https://api.github.com/repos/BestLmc/baozupo/labels{/name}",
	"releases_url": "https://api.github.com/repos/BestLmc/baozupo/releases{/id}",
	"deployments_url": "https://api.github.com/repos/BestLmc/baozupo/deployments",
	"created_at": "2022-09-27T11:49:36Z",
	"updated_at": "2022-09-30T03:14:55Z",
	"pushed_at": "2022-09-30T03:33:03Z",
	"git_url": "git://github.com/BestLmc/baozupo.git",
	"ssh_url": "git@github.com:BestLmc/baozupo.git",
	"clone_url": "https://github.com/BestLmc/baozupo.git",
	"svn_url": "https://github.com/BestLmc/baozupo",
	"homepage": null,
	"size": 18,
	"stargazers_count": 0,
	"watchers_count": 0,
	"language": "Java",
	"has_issues": true,
	"has_projects": true,
	"has_downloads": true,
	"has_wiki": true,
	"has_pages": false,
	"forks_count": 0,
	"mirror_url": null,
	"archived": false,
	"disabled": false,
	"open_issues_count": 0,
	"license": {
		"key": "apache-2.0",
		"name": "Apache License 2.0",
		"spdx_id": "Apache-2.0",
		"url": "https://api.github.com/licenses/apache-2.0",
		"node_id": "MDc6TGljZW5zZTI="
	},
	"allow_forking": true,
	"is_template": false,
	"web_commit_signoff_required": false,
	"topics": [],
	"visibility": "public",
	"forks": 0,
	"open_issues": 0,
	"watchers": 0,
	"default_branch": "main",
	"temp_clone_token": null,
	"network_count": 0,
	"subscribers_count": 1
}
`

## result
[![GitHub stars](https://img.shields.io/badge/dynamic/json?color=000000&label=GitHub%20stars&query=%24.stargazers_count&url=https%3A%2F%2Fapi.github.com%2Frepos%2FBestLmc%2Fbaozupo)](https://github.com/BestLmc/baozupo)

