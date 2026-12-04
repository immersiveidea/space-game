<script lang="ts">
  // Sets document.title per route. Must be rendered inside <Router>.
  import { useLocation } from 'svelte-routing';

  const BRAND = 'Flat Earth Defense';
  const HOME_TITLE = `${BRAND} – Free WebXR VR Space Shooter for Meta Quest & Browser`;
  const TITLES: Record<string, string> = {
    leaderboard: 'Leaderboard',
    controls: 'Controls',
    settings: 'Settings',
    profile: 'Profile',
    editor: 'Level Editor',
    play: 'Playing'
  };

  const location = useLocation();

  function titleFor(pathname: string): string {
    const section = pathname.split('/')[1] || '';
    const label = TITLES[section];
    return label ? `${label} – ${BRAND}` : HOME_TITLE;
  }

  $: document.title = titleFor($location.pathname);
</script>
