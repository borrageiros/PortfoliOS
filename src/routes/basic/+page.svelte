<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { page } from '$app/stores';
	import { loadData, isMobile } from '$lib/helpers';
	import { theme } from '$lib/theme/theme';
	import { locale } from '$lib/i18n/i18n';
	import { t } from '$lib/i18n/i18n';
	import Icon from '$lib/components/Icon.svelte';
	import VersionSwitchButton from '$lib/components/VersionSwitchButton.svelte';
	import { profileItems, type ProfileProps } from '$lib/interfaces/profileItems';
	import Information from '$lib/components/windows/profile/Information.svelte';
	import About from '$lib/components/windows/profile/About.svelte';
	import Career from '$lib/components/windows/profile/Career.svelte';
	import Projects from '$lib/components/windows/profile/Projects.svelte';
	import Languages from '$lib/components/windows/profile/Languages.svelte';
	import Skills from '$lib/components/windows/profile/Skills.svelte';
	import Informatic from '$lib/components/windows/profile/Informatic.svelte';
	import Certifications from '$lib/components/windows/profile/Certifications.svelte';
	import Contact from '$lib/components/windows/profile/Contact.svelte';
	import Reviews from '$lib/components/windows/profile/Reviews.svelte';
	import Complementary from '$lib/components/windows/profile/Complementary.svelte';
	import type {
		Information as InformationData,
		About as AboutData,
		Career as CareerData,
		Projects as ProjectsData,
		Languages as LanguagesData,
		Skills as SkillsData,
		Informatic as InformaticData,
		Certifications as CertificationsData,
		Contact as ContactData,
		Reviews as ReviewsData,
		Complementary as ComplementaryData
	} from '$lib/types/data';

	// State to store loaded data
	let information: InformationData | null = null;
	let about: AboutData | null = null;
	let projects: ProjectsData | null = null;
	let languages: LanguagesData | null = null;
	let skills: SkillsData | null = null;
	let informatic: InformaticData | null = null;
	let certifications: CertificationsData | null = null;
	let contact: ContactData | null = null;
	let reviews: ReviewsData | null = null;
	let complementary: ComplementaryData | null = null;
	let career: CareerData | null = null;

	// State for the active menu
	let activeMenu: ProfileProps['initialTab'] = 'information';

	// State for the collapsible menu
	let menuOpen = false;

	let isDesktop = false;

	// Modal
	let showWelcomeModal = true;
	let selectedTheme = $theme;
	let selectedLocale = $locale;
	const validProfileTabs = new Set(profileItems.map((item) => item.id));

	// Function to load all data
	async function loadAllData() {
		information = await loadData<InformationData>('information');
		about = await loadData<AboutData>('about');
		projects = await loadData<ProjectsData>('projects');
		languages = await loadData<LanguagesData>('languages');
		skills = await loadData<SkillsData>('skills');
		informatic = await loadData<InformaticData>('informatic');
		certifications = await loadData<CertificationsData>('certifications');
		contact = await loadData<ContactData>('contact');
		reviews = await loadData<ReviewsData>('reviews');
		complementary = await loadData<ComplementaryData>('complementary');
		career = await loadData<CareerData>('career');
	}

	// Function to change the active menu
	function setActiveMenu(menu: ProfileProps['initialTab']) {
		activeMenu = menu;
		const params = new URLSearchParams($page.url.searchParams);
		params.set('profile', menu);
		goto(`${$page.url.pathname}?${params.toString()}`, {
			replaceState: true,
			noScroll: true,
			keepFocus: true
		});
		if (!isDesktop) menuOpen = false;
	}

	// Function to show/hide the menu
	function toggleMenu() {
		menuOpen = !menuOpen;
	}

	// Function to apply theme immediately
	function applyTheme(newTheme: 'light' | 'dark') {
		selectedTheme = newTheme;
		theme.set(newTheme);
	}

	// Function to apply locale immediately
	function applyLocale(newLocale: 'en' | 'es') {
		selectedLocale = newLocale;
		locale.set(newLocale);
	}

	// Function for closing the modal
	function closeWelcomeModal() {
		showWelcomeModal = false;
	}

	onMount(() => {
		isDesktop = !isMobile();
		if (isDesktop) showWelcomeModal = false;
		const initialProfile = $page.url.searchParams.get('profile');
		if (initialProfile && validProfileTabs.has(initialProfile)) {
			activeMenu = initialProfile as ProfileProps['initialTab'];
		}

		loadAllData();

		// Subscribe to language changes to reload data
		const unsubscribe = locale.subscribe(() => {
			loadAllData();
		});

		return () => {
			// Cleanup when unmounting the component
			unsubscribe();
		};
	});

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'Enter') {
			//
		}
	}
</script>

<div class="mobile-profile" class:desktop={isDesktop}>
	{#if showWelcomeModal}
		<div class="modal-overlay">
			<div class="modal-container">
				<div class="modal-header">
					<h2>{$t('mobile.desktopRecommendation.title')}</h2>
				</div>
				<div class="modal-content">
					<div class="modal-icon">
						<Icon name="monitor" size="48" />
					</div>
					<p class="modal-message">{$t('mobile.desktopRecommendation.message')}</p>

					<div class="preference-section">
						<h3>{$t('mobile.preferences.language')}</h3>
						<div class="preference-options">
							<button
								class="preference-option {selectedLocale === 'en' ? 'active' : ''}"
								on:click={() => applyLocale('en')}
							>
								{$t('mobile.preferences.english')}
							</button>
							<button
								class="preference-option {selectedLocale === 'es' ? 'active' : ''}"
								on:click={() => applyLocale('es')}
							>
								{$t('mobile.preferences.spanish')}
							</button>
						</div>
					</div>

					<div class="preference-section">
						<h3>{$t('mobile.preferences.theme')}</h3>
						<div class="preference-options">
							<button
								class="preference-option {selectedTheme === 'light' ? 'active' : ''}"
								on:click={() => applyTheme('light')}
							>
								<Icon name="sun" size="18" />
								<span>{$t('mobile.preferences.light')}</span>
							</button>
							<button
								class="preference-option {selectedTheme === 'dark' ? 'active' : ''}"
								on:click={() => applyTheme('dark')}
							>
								<Icon name="moon" size="18" />
								<span>{$t('mobile.preferences.dark')}</span>
							</button>
						</div>
					</div>
				</div>
				<div class="modal-footer">
					<button class="modal-button primary" on:click={closeWelcomeModal}
						>{$t('mobile.preferences.continue')}</button
					>
				</div>
			</div>
		</div>
	{/if}

	<div class="sidebar" class:open={menuOpen || isDesktop}>
		<div class="menu-header">
			{#if !isDesktop}
				<button class="menu-close" on:click={toggleMenu} aria-label="Close menu">
					<Icon name="x" size="24" />
				</button>
			{/if}
			<span>{(information && information.alias) || ''}</span>
		</div>
		<div class="menu-items">
			{#each profileItems as item (item.id)}
				<div
					class="menu-item {activeMenu === item.id ? 'active' : ''}"
					on:click={() => setActiveMenu(item.id as ProfileProps['initialTab'])}
					on:keydown={handleKeydown}
					role="button"
					tabindex="0"
				>
					<Icon name={item.icon} size="18" />
					<span>{$t(item.label)}</span>
				</div>
			{/each}

			<!-- Divider -->
			<div class="menu-separator"></div>

			<!-- Preferences -->
			<div class="preferences-section">
				<!-- Change theme -->
				<div class="preference-title">
					<Icon name="sun" size="18" />
					<span>{$t('mobile.preferences.theme')}</span>
				</div>
				<div class="theme-buttons">
					<button
						class="theme-button {$theme === 'light' ? 'active' : ''}"
						on:click={() => applyTheme('light')}
						aria-label="Light theme"
					>
						<Icon name="sun" size="16" />
						<span>{$t('mobile.preferences.light')}</span>
					</button>
					<button
						class="theme-button {$theme === 'dark' ? 'active' : ''}"
						on:click={() => applyTheme('dark')}
						aria-label="Dark theme"
					>
						<Icon name="moon" size="16" />
						<span>{$t('mobile.preferences.dark')}</span>
					</button>
				</div>

				<!-- Change language -->
				<div class="preference-title">
					<Icon name="globe" size="18" />
					<span>{$t('mobile.preferences.language')}</span>
				</div>
				<div class="language-buttons">
					<button
						class="language-button {$locale === 'en' ? 'active' : ''}"
						on:click={() => applyLocale('en')}
						aria-label="English"
					>
						<span>{$t('mobile.preferences.english')}</span>
					</button>
					<button
						class="language-button {$locale === 'es' ? 'active' : ''}"
						on:click={() => applyLocale('es')}
						aria-label="Español"
					>
						<span>{$t('mobile.preferences.spanish')}</span>
					</button>
				</div>

				{#if isDesktop}
					<div class="menu-separator" style="margin: 20px 0;"></div>
					<VersionSwitchButton
						label={$t('mobile.preferences.switchToDesktop')}
						title={$t('mobile.preferences.switchToDesktop')}
						destination="/login"
						icon="monitor"
						variant="menu"
						fullWidth={true}
					/>
				{/if}
			</div>
		</div>
	</div>

	<div class="main-content">
		<header class="profile-header" class:hidden={isDesktop}>
			{#if !isDesktop}
				<button class="menu-button" on:click={toggleMenu} aria-label="Menu">
					<Icon name="menu" size="24" />
				</button>
			{/if}
			<h1>{$t(`profile.${activeMenu}`)}</h1>
		</header>

		<div class="content-area">
			<div class="content-inner">
			{#if activeMenu === 'information' && information}
				<Information {information} isMobileVersion={true} />
			{:else if activeMenu === 'about' && about}
				<About {about} isMobileVersion={true} isDesktopInMobileVersion={isDesktop} />
			{:else if activeMenu === 'career' && career}
				<Career {career} isMobileVersion={true} isDesktopInMobileVersion={isDesktop} />
			{:else if activeMenu === 'projects' && projects}
				<Projects {projects} isMobileVersion={true} isDesktopInMobileVersion={isDesktop} />
			{:else if activeMenu === 'languages' && languages}
				<Languages {languages} />
			{:else if activeMenu === 'skills' && skills}
				<Skills {skills} />
			{:else if activeMenu === 'informatic' && informatic}
				<Informatic {informatic} />
			{:else if activeMenu === 'certifications' && certifications}
				<Certifications {certifications} />
			{:else if activeMenu === 'contact' && contact}
				<Contact {contact} />
			{:else if activeMenu === 'reviews' && reviews}
				<Reviews {reviews} isMobileVersion={!isDesktop} />
			{:else if activeMenu === 'complementary' && complementary}
				<Complementary {complementary} />
			{:else}
				<div class="loading">
					<span>{$t('profile.loading')}</span>
				</div>
			{/if}
			</div>
		</div>
	</div>

	{#if menuOpen && !isDesktop}
		<div class="overlay" on:click={toggleMenu} aria-hidden="true"></div>
	{/if}
</div>

<style>
	.mobile-profile {
		width: 100%;
		height: 100vh;
		display: flex;
		flex-direction: column;
		background-color: var(--window-bg);
		color: var(--text-primary);
		overflow: hidden;
		position: relative;
	}

	.profile-header {
		height: 60px;
		background-color: var(--window-header);
		display: flex;
		align-items: center;
		padding: 0 16px;
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
		z-index: 2;
		position: sticky;
		top: 0;
	}

	.menu-button {
		background: none;
		border: none;
		color: var(--text-primary);
		margin-right: 16px;
		padding: 8px;
		cursor: pointer;
	}

	.profile-header h1 {
		font-size: 1.2rem;
		font-weight: 500;
		margin: 0;
	}

	.sidebar {
		position: fixed;
		top: 0;
		left: -280px;
		width: 280px;
		height: 100%;
		background-color: var(--window-header);
		z-index: 1000;
		transition: left 0.3s ease;
		box-shadow: 2px 0 8px rgba(0, 0, 0, 0.2);
		display: flex;
		flex-direction: column;
		overflow-y: hidden;
	}

	.sidebar.open {
		left: 0;
	}

	.menu-header {
		height: 60px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0 16px;
		border-bottom: 1px solid var(--border-light);
		color: var(--text-primary);
		font-weight: bold;
	}

	.menu-close {
		background: none;
		border: none;
		color: var(--text-primary);
		padding: 8px;
		cursor: pointer;
	}

	.menu-items {
		flex: 1;
		overflow-y: auto;
		padding: 8px 0;
		padding-bottom: 20px;
		scrollbar-width: thin;
		scrollbar-color: var(--taskbar-active) var(--window-header);
		-webkit-overflow-scrolling: touch;
	}

	.menu-items::-webkit-scrollbar {
		width: 6px;
	}

	.menu-items::-webkit-scrollbar-track {
		background: var(--window-header);
	}

	.menu-items::-webkit-scrollbar-thumb {
		background-color: var(--taskbar-active);
		border-radius: 3px;
		border: 1px solid var(--window-header);
	}

	.menu-items::-webkit-scrollbar-thumb:hover {
		background-color: var(--win-accent);
	}

	.menu-item {
		display: flex;
		align-items: center;
		gap: 12px;
		padding: 16px 20px;
		cursor: pointer;
		transition: background-color 0.2s;
		color: var(--text-primary);
	}

	.menu-item:hover {
		background-color: var(--taskbar-hover);
	}

	.menu-item.active {
		background-color: var(--win-accent);
		color: white;
	}

	.content-area {
		flex: 1;
		overflow-y: auto;
		padding: 16px;
		padding-bottom: 60px;
		scrollbar-width: thin;
		scrollbar-color: var(--taskbar-active) var(--window-bg);
	}

	.content-area::-webkit-scrollbar {
		width: 6px;
	}

	.content-area::-webkit-scrollbar-track {
		background: var(--window-bg);
	}

	.content-area::-webkit-scrollbar-thumb {
		background-color: var(--taskbar-active);
		border-radius: 3px;
		border: 1px solid var(--window-bg);
	}

	.content-area::-webkit-scrollbar-thumb:hover {
		background-color: var(--win-accent);
	}

	.overlay {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		background-color: rgba(0, 0, 0, 0.5);
		z-index: 999;
	}

	h2 {
		display: flex;
		align-items: center;
		gap: 8px;
		color: var(--win-accent);
		margin: 24px 0 16px 0;
		font-size: 1.3rem;
	}

	h3 {
		display: flex;
		align-items: center;
		gap: 8px;
		margin: 20px 0 8px 0;
		font-size: 1.1rem;
	}

	/* Loading state */
	.loading {
		display: flex;
		align-items: center;
		justify-content: center;
		height: 70vh;
		font-size: 1.2rem;
		color: var(--text-secondary);
	}

	/* Modal styles */
	.modal-overlay {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		background-color: rgba(0, 0, 0, 0.7);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 2000;
	}

	.modal-container {
		width: 90%;
		max-width: 420px;
		background-color: var(--window-header);
		border-radius: 12px;
		box-shadow: 0 4px 24px rgba(0, 0, 0, 0.2);
		overflow: hidden;
		display: flex;
		flex-direction: column;
		max-height: 90vh;
	}

	.modal-header {
		padding: 16px;
		border-bottom: 1px solid var(--border-light);
	}

	.modal-header h2 {
		margin: 0;
		font-size: 1.3rem;
		color: var(--text-primary);
		display: block;
		text-align: center;
	}

	.modal-content {
		padding: 20px;
		overflow-y: auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 16px;
	}

	.modal-icon {
		color: var(--win-accent);
		margin-bottom: 8px;
	}

	.modal-message {
		text-align: center;
		line-height: 1.5;
		font-size: 1.1rem;
		margin: 0;
	}

	.modal-footer {
		padding: 16px;
		border-top: 1px solid var(--border-light);
		display: flex;
		flex-direction: column;
		gap: 10px;
	}

	.modal-button {
		padding: 12px 20px;
		border-radius: 6px;
		border: none;
		font-weight: 500;
		cursor: pointer;
		font-size: 1rem;
		transition: background-color 0.2s;
		width: 100%;
		text-align: center;
		text-decoration: none;
	}

	.modal-button.primary {
		background-color: var(--win-accent);
		color: white;
	}

	.preference-section {
		width: 100%;
		margin-bottom: 16px;
	}

	.preference-section h3 {
		margin: 0 0 12px 0;
		font-size: 1.1rem;
		color: var(--text-primary);
		display: block;
	}

	.preference-options {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		width: 100%;
	}

	.preference-option {
		flex: 1;
		min-width: 80px;
		padding: 10px;
		border: 1px solid var(--border-light);
		border-radius: 6px;
		background-color: transparent;
		color: var(--text-primary);
		cursor: pointer;
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 8px;
		transition: all 0.2s;
	}

	.preference-option.active {
		background-color: var(--win-accent);
		color: white;
		border-color: var(--win-accent);
	}

	@media (min-width: 480px) {
		.modal-footer {
			flex-direction: row;
		}
	}

	.menu-separator {
		height: 1px;
		background-color: var(--border-light);
		margin: 15px 20px;
	}

	.preferences-section {
		padding: 0 20px;
		padding-bottom: 30px;
	}

	.preference-title {
		display: flex;
		align-items: center;
		gap: 8px;
		margin-top: 15px;
		margin-bottom: 10px;
		color: var(--text-secondary);
		font-size: 0.9rem;
	}

	.theme-buttons,
	.language-buttons {
		display: flex;
		gap: 8px;
		width: 100%;
	}

	.theme-button,
	.language-button {
		flex: 1;
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 8px;
		padding: 8px 12px;
		background-color: var(--taskbar-bg);
		border: 1px solid var(--border-light);
		border-radius: 4px;
		color: var(--text-primary);
		font-size: 0.85rem;
		cursor: pointer;
		transition: all 0.2s ease;
	}

	.theme-button.active,
	.language-button.active {
		background-color: var(--win-accent);
		color: white;
		border-color: var(--win-accent);
	}

	.main-content {
		flex: 1;
		display: flex;
		flex-direction: column;
		overflow: hidden;
	}

	.mobile-profile.desktop {
		flex-direction: row;
	}

	.mobile-profile.desktop .sidebar {
		position: sticky;
		top: 0;
		left: 0;
		height: 100vh;
		flex-shrink: 0;
		transition: none;
		box-shadow: 2px 0 8px rgba(0, 0, 0, 0.1);
	}

	.profile-header.hidden {
		display: none;
	}

	/* Basic version on desktop: centered, readable column */
	.mobile-profile.desktop .content-area {
		padding: 40px 48px 80px;
	}

	.mobile-profile.desktop .content-inner {
		max-width: 1120px;
		margin: 0 auto;
	}

	.mobile-profile.desktop .menu-header {
		justify-content: flex-start;
		padding: 0 20px;
		font-size: 1rem;
	}
</style>
