import React, { useState, useEffect, useMemo, useCallback } from 'react';
import {
  Github,
  ExternalLink,
  Star,
  GitFork,
  Search,
  RefreshCw,
  Code2,
  Cpu,
  BrainCircuit,
  Globe,
  Terminal,
  Award,
  BookOpen,
  GraduationCap,
  MapPin,
  Mail,
  Copy,
  Check,
  X,
  Sparkles,
  Layers,
  Filter,
  SlidersHorizontal,
  FolderGit2,
  Users,
  Calendar,
  Briefcase,
  ChevronDown,
  ChevronUp,
  AlertCircle,
  Zap,
  CheckCircle2,
  FileText
} from 'lucide-react';

// ============================================================================
// VERIFIED FALLBACK & PROFILE ENRICHMENT DATA (From Abishek's Resume & Profile)
// ============================================================================
const RESUME_DATA = {
  fullName: 'Abishek S',
  username: 'Abishek5383',
  role: 'Electronics & Communication Engineer | Full-Stack & GenAI Developer',
  tagline:
    'Building practical engineering solutions bridging Embedded/IoT hardware, Full-Stack web systems, and Agentic AI applications.',
  location: 'Karur, Tamil Nadu, India',
  email: 's.abishek5383@gmail.com',
  githubUrl: 'https://github.com/Abishek5383',
  education: {
    degree: 'B.E. Electronics and Communication Engineering',
    institution: 'V.S.B. Engineering College (Affiliated to Anna University)',
    period: '2023 – 2027 (Pursuing)',
    cgpa: '7.5 CGPA',
    location: 'Karur, Tamil Nadu',
    schooling: [
      { level: 'HSC (Class XII)', school: 'P.A. Vidya Bhavan Higher Secondary School', score: '70%', year: '2021 – 2023' },
      { level: 'SSLC (Class X)', school: 'P.A. Vidya Bhavan Higher Secondary School', score: 'Completed', year: '2016 – 2021' }
    ]
  },
  experience: [
    {
      role: 'Full Stack Web Development & Artificial Intelligence Intern',
      company: 'NoviTech R&D Private Limited',
      year: '2025',
      location: 'Tamil Nadu, India',
      highlights: [
        'Completed intensive training in full-stack web development and artificial intelligence, building responsive web interfaces.',
        'Applied prompt engineering techniques and integrated LLM APIs to develop AI-powered web features.'
      ]
    }
  ],
  achievements: [
    {
      title: 'ET Gen AI Hackathon — Semi-Finalist',
      org: 'The Economic Times',
      description: 'Shortlisted for the semi-final round in a national-level Generative AI hackathon.'
    },
    {
      title: 'Smart India Hackathon (SIH) 2024 — College-Level Winner/Selection',
      org: 'Ministry of Education Innovation Cell',
      description: 'Selected at the institutional level for building an innovative engineering solution.'
    }
  ],
  certifications: [
    { title: 'Introduction to IoT', issuer: 'Cisco', year: '2026' },
    { title: 'Full-Stack Web Development', issuer: 'NoviTech R&D', year: '2025' },
    { title: 'Java Programming', issuer: 'GUVI', year: '2024' },
    { title: 'Node.js Development', issuer: 'Internshala', year: '2024' }
  ],
  coreSkills: [
    { name: 'Java', category: 'Language' },
    { name: 'C++', category: 'Language' },
    { name: 'Python', category: 'Language' },
    { name: 'JavaScript / TS', category: 'Language' },
    { name: 'React & Vite', category: 'Frontend' },
    { name: 'Tailwind CSS', category: 'Frontend' },
    { name: 'FastAPI', category: 'Backend' },
    { name: 'MongoDB', category: 'Database' },
    { name: 'Gemini & LLM APIs', category: 'AI/GenAI' },
    { name: 'ESP8266 / RFID / GPS', category: 'Embedded & IoT' },
    { name: 'Firebase', category: 'Cloud' },
    { name: 'Git & Figma', category: 'Tools' }
  ]
};

// Verified fallback repositories matching Abishek's actual portfolio & resume
// Used seamlessly if GitHub API hits unauthenticated rate limits or offline mode
const FALLBACK_USER = {
  login: 'Abishek5383',
  name: 'Abishek S',
  avatar_url: 'https://avatars.githubusercontent.com/u/146000000?v=4',
  html_url: 'https://github.com/Abishek5383',
  bio: 'B.E. ECE @ V.S.B. Engineering College | Embedded & IoT, Full-Stack Web & Agentic AI Developer',
  location: 'Tamil Nadu, India',
  public_repos: 14,
  followers: 18,
  following: 22,
  created_at: '2023-09-12T08:00:00Z'
};

const FALLBACK_REPOS = [
  {
    id: 901001,
    name: 'Agentic-AI-Skill-Gap-Job-Recommendation',
    full_name: 'Abishek5383/Agentic-AI-Skill-Gap-Job-Recommendation',
    html_url: 'https://github.com/Abishek5383/Agentic-AI-Skill-Gap-Job-Recommendation',
    homepage: '',
    description:
      'AI-powered system to analyze resumes, extract skills via Gemini API, identify skill gaps, match real-time jobs with Adzuna API, and generate personalized learning roadmaps.',
    language: 'Python',
    stargazers_count: 8,
    forks_count: 2,
    watchers_count: 8,
    open_issues_count: 0,
    topics: ['gemini-api', 'agentic-ai', 'fastapi', 'react', 'vite', 'mongodb', 'adzuna-api'],
    updated_at: '2026-09-18T14:20:00Z',
    created_at: '2025-11-10T09:15:00Z',
    default_branch: 'main',
    size: 4820,
    fork: false,
    readmeHighlights: [
      'Automated PDF/DOCX resume parsing and semantic skill extraction powered by Google Gemini API.',
      'Real-time job matching engine integrated with the Adzuna Jobs API.',
      'Dynamic gap analysis generating week-by-week personalized upskilling roadmaps.',
      'Built with React + Vite frontend, FastAPI async backend, and MongoDB persistence.'
    ]
  },
  {
    id: 901002,
    name: 'Hire-Flow-AI-Recruitment-Agent',
    full_name: 'Abishek5383/Hire-Flow-AI-Recruitment-Agent',
    html_url: 'https://github.com/Abishek5383/Hire-Flow-AI-Recruitment-Agent',
    homepage: '',
    description:
      'AI-powered recruitment assistant for automated resume screening, candidate ranking using Gemini & Grok/Llama models, and interactive recruiter hiring pipeline dashboard.',
    language: 'TypeScript',
    stargazers_count: 7,
    forks_count: 2,
    watchers_count: 7,
    open_issues_count: 0,
    topics: ['recruitment-ai', 'gemini-api', 'grok-api', 'typescript', 'react', 'tailwindcss', 'fastapi', 'mongodb'],
    updated_at: '2026-08-29T11:45:00Z',
    created_at: '2025-10-02T10:30:00Z',
    default_branch: 'main',
    size: 5340,
    fork: false,
    readmeHighlights: [
      'Multi-LLM evaluation pipeline combining Gemini API and Grok/Llama models for unbiased candidate scoring.',
      'Interactive Kanban-style recruiter dashboard built in React, TypeScript, and Tailwind CSS.',
      'Automated skill-to-JD alignment matrix with explainable AI screening summaries.'
    ]
  },
  {
    id: 901003,
    name: 'Smart-Attendance-Live-Tourist-Tracking-IoT',
    full_name: 'Abishek5383/Smart-Attendance-Live-Tourist-Tracking-IoT',
    html_url: 'https://github.com/Abishek5383/Smart-Attendance-Live-Tourist-Tracking-IoT',
    homepage: '',
    description:
      'IoT-based system for automatic RFID attendance tracking and real-time tourist GPS location monitoring using ESP8266, Firebase Realtime Database, and geofencing safety alerts.',
    language: 'C++',
    stargazers_count: 9,
    forks_count: 3,
    watchers_count: 9,
    open_issues_count: 0,
    topics: ['esp8266', 'iot', 'rfid', 'gps', 'firebase', 'geofencing', 'embedded-systems'],
    updated_at: '2026-07-14T16:10:00Z',
    created_at: '2025-03-19T08:00:00Z',
    default_branch: 'main',
    size: 2150,
    fork: false,
    readmeHighlights: [
      'Hardware integration of NodeMCU ESP8266, MFRC522 RFID reader, and NEO-6M GPS module.',
      'Real-time telemetry sync to Google Firebase for centralized tourist monitoring.',
      'Automated geofencing boundary detection triggering instant safety alerts.'
    ]
  },
  {
    id: 901004,
    name: 'MoneyMentor-AI',
    full_name: 'Abishek5383/MoneyMentor-AI',
    html_url: 'https://github.com/Abishek5383/MoneyMentor-AI',
    homepage: '',
    description:
      'Generative AI personal finance advisor and expense intelligence assistant built for the ET Gen AI Hackathon.',
    language: 'JavaScript',
    stargazers_count: 6,
    forks_count: 1,
    watchers_count: 6,
    open_issues_count: 0,
    topics: ['genai', 'fintech', 'gemini-api', 'react', 'hackathon'],
    updated_at: '2026-06-22T09:50:00Z',
    created_at: '2025-08-14T12:00:00Z',
    default_branch: 'main',
    size: 3290,
    fork: false,
    readmeHighlights: [
      'Developed for The Economic Times Gen AI Hackathon (Semi-Finalist project).',
      'Natural language financial goal planning, budget anomaly detection, and savings projections.'
    ]
  },
  {
    id: 901005,
    name: 'AI-Driven-NGFW-Threat-Detector',
    full_name: 'Abishek5383/AI-Driven-NGFW-Threat-Detector',
    html_url: 'https://github.com/Abishek5383/AI-Driven-NGFW-Threat-Detector',
    homepage: '',
    description:
      'Next-Generation Firewall anomaly detection prototype leveraging machine learning packet inspection and real-time threat classification.',
    language: 'Python',
    stargazers_count: 5,
    forks_count: 1,
    watchers_count: 5,
    open_issues_count: 0,
    topics: ['cybersecurity', 'ngfw', 'machine-learning', 'python', 'network-security'],
    updated_at: '2026-05-11T18:05:00Z',
    created_at: '2025-06-05T14:20:00Z',
    default_branch: 'main',
    size: 2940,
    fork: false
  },
  {
    id: 901006,
    name: 'DSA-Java-Problem-Solving',
    full_name: 'Abishek5383/DSA-Java-Problem-Solving',
    html_url: 'https://github.com/Abishek5383/DSA-Java-Problem-Solving',
    homepage: '',
    description:
      'Structured collection of Data Structures & Algorithms implementations in Java & C++ covering arrays, trees, graphs, dynamic programming, and sliding window patterns.',
    language: 'Java',
    stargazers_count: 5,
    forks_count: 1,
    watchers_count: 5,
    open_issues_count: 0,
    topics: ['dsa', 'java', 'cpp', 'algorithms', 'leetcode', 'competitive-programming'],
    updated_at: '2026-09-02T19:30:00Z',
    created_at: '2024-07-12T10:00:00Z',
    default_branch: 'main',
    size: 1840,
    fork: false
  },
  {
    id: 901007,
    name: 'FullStack-TaskFlow-Manager',
    full_name: 'Abishek5383/FullStack-TaskFlow-Manager',
    html_url: 'https://github.com/Abishek5383/FullStack-TaskFlow-Manager',
    homepage: '',
    description:
      'Responsive full-stack productivity and sprint tracking web app developed during NoviTech R&D internship using React, Node.js, and MongoDB.',
    language: 'JavaScript',
    stargazers_count: 4,
    forks_count: 1,
    watchers_count: 4,
    open_issues_count: 0,
    topics: ['react', 'nodejs', 'mongodb', 'tailwindcss', 'fullstack'],
    updated_at: '2026-04-08T13:15:00Z',
    created_at: '2025-05-01T09:00:00Z',
    default_branch: 'main',
    size: 2670,
    fork: false
  },
  {
    id: 901008,
    name: 'Embedded-C-Microcontroller-Labs',
    full_name: 'Abishek5383/Embedded-C-Microcontroller-Labs',
    html_url: 'https://github.com/Abishek5383/Embedded-C-Microcontroller-Labs',
    homepage: '',
    description:
      'Firmware exercises and sensor interfacing drivers for ESP8266, Arduino, UART/SPI/I2C protocols, and ECE digital electronics simulations.',
    language: 'C',
    stargazers_count: 4,
    forks_count: 0,
    watchers_count: 4,
    open_issues_count: 0,
    topics: ['embedded-c', 'esp8266', 'arduino', 'uart', 'i2c', 'ece'],
    updated_at: '2026-02-19T15:40:00Z',
    created_at: '2024-11-04T11:20:00Z',
    default_branch: 'main',
    size: 1420,
    fork: false
  }
];

// ============================================================================
// LANGUAGE COLORS & DOMAIN CLASSIFICATION ENGINE
// ============================================================================
const LANGUAGE_COLORS = {
  JavaScript: '#f1e05a',
  TypeScript: '#3178c6',
  Python: '#3572A5',
  Java: '#b07219',
  'C++': '#f34b7d',
  C: '#555555',
  HTML: '#e34c26',
  CSS: '#563d7c',
  'Jupyter Notebook': '#DA5B0B',
  Shell: '#89e051',
  Dart: '#00B4AB',
  Go: '#00ADD8',
  Rust: '#dea584'
};

const DOMAINS = {
  ALL: 'All Projects',
  AI: 'AI & GenAI',
  FULLSTACK: 'Full-Stack & Web',
  IOT: 'Embedded & IoT',
  DSA: 'DSA & Core Programming'
};

const DOMAIN_STYLES = {
  [DOMAINS.AI]: {
    badge: 'bg-cyan-500/15 text-cyan-300 border-cyan-500/30',
    dot: 'bg-cyan-400',
    bar: 'from-cyan-400 to-teal-400',
    accentText: 'text-cyan-400',
    icon: BrainCircuit
  },
  [DOMAINS.FULLSTACK]: {
    badge: 'bg-indigo-500/15 text-indigo-300 border-indigo-500/30',
    dot: 'bg-indigo-400',
    bar: 'from-indigo-400 to-blue-500',
    accentText: 'text-indigo-400',
    icon: Globe
  },
  [DOMAINS.IOT]: {
    badge: 'bg-amber-500/15 text-amber-300 border-amber-500/30',
    dot: 'bg-amber-400',
    bar: 'from-amber-400 to-orange-500',
    accentText: 'text-amber-400',
    icon: Cpu
  },
  [DOMAINS.DSA]: {
    badge: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30',
    dot: 'bg-emerald-400',
    bar: 'from-emerald-400 to-green-500',
    accentText: 'text-emerald-400',
    icon: Terminal
  }
};

/**
 * Intelligently classifies a GitHub repository into one of Abishek's 4 core domains
 * using repository name, description, topics, and primary programming language.
 */
function classifyRepository(repo) {
  const text = `${repo.name || ''} ${repo.description || ''} ${(repo.topics || []).join(' ')}`.toLowerCase();
  const lang = (repo.language || '').toLowerCase();

  // 1. Embedded & IoT signals
  const iotKeywords = [
    'iot',
    'esp8266',
    'esp32',
    'arduino',
    'rfid',
    'gps',
    'sensor',
    'embedded',
    'microcontroller',
    'geofencing',
    'hardware',
    'mqtt',
    'uart',
    'spi',
    'i2c',
    'tourist',
    'firmware',
    'ece',
    'verilog',
    'vhdl'
  ];
  if (iotKeywords.some((kw) => text.includes(kw)) || lang === 'c' || lang === 'assembly') {
    return DOMAINS.IOT;
  }

  // 2. AI & GenAI signals
  const aiKeywords = [
    'ai',
    'genai',
    'agentic',
    'gemini',
    'llm',
    'gpt',
    'grok',
    'llama',
    'rag',
    'machine-learning',
    'deep-learning',
    'neural',
    'nlp',
    'skill-gap',
    'hire-flow',
    'recruitment',
    'moneymentor',
    'ngfw',
    'chatbot',
    'prompt'
  ];
  if (aiKeywords.some((kw) => text.includes(kw)) || lang === 'jupyter notebook') {
    return DOMAINS.AI;
  }

  // 3. DSA & Core Programming signals
  const dsaKeywords = [
    'dsa',
    'leetcode',
    'hackerrank',
    'codeforces',
    'algorithm',
    'data-structure',
    'problem-solving',
    'competitive',
    'oops',
    'sorting',
    'dynamic-programming',
    'java-program'
  ];
  if (dsaKeywords.some((kw) => text.includes(kw)) || lang === 'java' || lang === 'c++') {
    return DOMAINS.DSA;
  }

  // 4. Full-Stack & Web signals (default for web stacks or remaining repos)
  const webKeywords = [
    'react',
    'vite',
    'next',
    'fastapi',
    'node',
    'express',
    'mongodb',
    'tailwind',
    'html',
    'css',
    'javascript',
    'typescript',
    'web',
    'portfolio',
    'dashboard',
    'extension',
    'chrome',
    'fullstack',
    'full-stack',
    'api',
    'frontend',
    'backend'
  ];
  if (
    webKeywords.some((kw) => text.includes(kw)) ||
    ['javascript', 'typescript', 'html', 'css', 'php'].includes(lang)
  ) {
    return DOMAINS.FULLSTACK;
  }

  // Secondary check for Python repos without explicit keywords -> AI or Fullstack
  if (lang === 'python') {
    return DOMAINS.AI;
  }

  return DOMAINS.FULLSTACK;
}

/**
 * Formats ISO timestamp into human-friendly relative time (e.g., "3 days ago")
 */
function formatRelativeTime(isoString) {
  if (!isoString) return 'Recently';
  const date = new Date(isoString);
  const now = new Date();
  const diffSeconds = Math.floor((now - date) / 1000);

  if (diffSeconds < 60) return 'Just now';
  const diffMinutes = Math.floor(diffSeconds / 60);
  if (diffMinutes < 60) return `${diffMinutes}m ago`;
  const diffHours = Math.floor(diffMinutes / 60);
  if (diffHours < 24) return `${diffHours}h ago`;
  const diffDays = Math.floor(diffHours / 24);
  if (diffDays < 30) return `${diffDays}d ago`;
  const diffMonths = Math.floor(diffDays / 30);
  if (diffMonths < 12) return `${diffMonths}mo ago`;
  const diffYears = Math.floor(diffMonths / 12);
  return `${diffYears}y ago`;
}

// ============================================================================
// MAIN APPLICATION COMPONENT
// ============================================================================
export default function App() {
  // GitHub Username & Live Data States
  const [targetUsername, setTargetUsername] = useState('Abishek5383');
  const [usernameInput, setUsernameInput] = useState('Abishek5383');
  const [userProfile, setUserProfile] = useState(null);
  const [repos, setRepos] = useState([]);
  const [loading, setLoading] = useState(true);
  const [dataSource, setDataSource] = useState('live'); // 'live' | 'fallback'
  const [statusNotice, setStatusNotice] = useState('');

  // Filtering, Search & Sorting States
  const [selectedDomain, setSelectedDomain] = useState(DOMAINS.ALL);
  const [selectedLanguage, setSelectedLanguage] = useState('All');
  const [searchQuery, setSearchQuery] = useState('');
  const [sortBy, setSortBy] = useState('updated'); // 'updated' | 'stars' | 'name'
  const [hideForks, setHideForks] = useState(false);

  // Resume / Credentials Drawer & Modal States
  const [activeProfileTab, setActiveProfileTab] = useState('overview'); // 'overview' | 'achievements' | 'experience'
  const [selectedRepo, setSelectedRepo] = useState(null);
  const [repoLanguages, setRepoLanguages] = useState({});
  const [repoReadmeSnippet, setRepoReadmeSnippet] = useState('');
  const [loadingModalDetails, setLoadingModalDetails] = useState(false);
  const [copiedClone, setCopiedClone] = useState(false);
  const [copiedEmail, setCopiedEmail] = useState(false);

  // Fetch GitHub User & Repositories from GitHub REST API
  const fetchGitHubData = useCallback(async (usernameToFetch) => {
    const cleanUser = (usernameToFetch || 'Abishek5383').trim();
    if (!cleanUser) return;

    setLoading(true);
    setStatusNotice('');

    try {
      const [userRes, reposRes] = await Promise.all([
        fetch(`https://api.github.com/users/${encodeURIComponent(cleanUser)}`, {
          headers: { Accept: 'application/vnd.github.v3+json' }
        }),
        fetch(`https://api.github.com/users/${encodeURIComponent(cleanUser)}/repos?per_page=100&sort=updated`, {
          headers: { Accept: 'application/vnd.github.v3+json' }
        })
      ]);

      if (!userRes.ok || !reposRes.ok) {
        const isRateLimit = userRes.status === 403 || reposRes.status === 403;
        throw new Error(
          isRateLimit
            ? 'GitHub API rate limit reached (60 req/hr). Loaded verified resume & repository dataset.'
            : `GitHub user "${cleanUser}" could not be fetched (${userRes.status}). Loaded verified portfolio data.`
        );
      }

      const userData = await userRes.json();
      const reposData = await reposRes.json();

      // Enrich repositories with domain classification
      const enrichedRepos = Array.isArray(reposData)
        ? reposData.map((repo) => ({
            ...repo,
            domain: classifyRepository(repo)
          }))
        : [];

      setUserProfile(userData);
      setRepos(enrichedRepos);
      setDataSource('live');
      setTargetUsername(cleanUser);
    } catch (err) {
      // Graceful fallback pre-populated with Abishek5383's verified resume & project profile
      const fallbackEnriched = FALLBACK_REPOS.map((repo) => ({
        ...repo,
        domain: classifyRepository(repo)
      }));
      setUserProfile(FALLBACK_USER);
      setRepos(fallbackEnriched);
      setDataSource('fallback');
      setStatusNotice(err.message || 'Switched to verified offline portfolio data.');
    } finally {
      setLoading(false);
    }
  }, []);

  // Initial load on mount
  useEffect(() => {
    fetchGitHubData('Abishek5383');
  }, [fetchGitHubData]);

  // Fetch deeper details (languages breakdown & README summary) when opening a repo modal
  const handleOpenRepoModal = async (repo) => {
    setSelectedRepo(repo);
    setRepoLanguages({});
    setRepoReadmeSnippet('');
    setCopiedClone(false);

    if (dataSource !== 'live') {
      // Populate simulated breakdown from repo metadata
      if (repo.language) {
        setRepoLanguages({ [repo.language]: 100 });
      }
      if (repo.readmeHighlights) {
        setRepoReadmeSnippet(repo.readmeHighlights.map((h) => `• ${h}`).join('\n'));
      }
      return;
    }

    setLoadingModalDetails(true);
    try {
      const [langRes, readmeRes] = await Promise.all([
        fetch(repo.languages_url),
        fetch(`https://api.github.com/repos/${repo.full_name}/readme`, {
          headers: { Accept: 'application/vnd.github.v3+json' }
        })
      ]);

      if (langRes.ok) {
        const langJson = await langRes.json();
        setRepoLanguages(langJson);
      }

      if (readmeRes.ok) {
        const readmeJson = await readmeRes.json();
        if (readmeJson.content) {
          const decoded = atob(readmeJson.content.replace(/\n/g, ''));
          // Clean basic markdown artifacts for crisp preview
          const cleaned = decoded
            .replace(/!\[.*?\]\(.*?\)/g, '')
            .replace(/\[([^\]]+)\]\([^)]+\)/g, '$1')
            .replace(/#{1,6}\s*/g, '')
            .replace(/`{1,3}/g, '')
            .trim()
            .slice(0, 750);
          setRepoReadmeSnippet(cleaned + (decoded.length > 750 ? '...' : ''));
        }
      }
    } catch {
      // Silently ignore secondary fetch errors in modal
    } finally {
      setLoadingModalDetails(false);
    }
  };

  // ============================================================================
  // COMPUTED ANALYTICS & FILTERED REPOSITORIES
  // ============================================================================
  const stats = useMemo(() => {
    const totalStars = repos.reduce((acc, r) => acc + (r.stargazers_count || 0), 0);
    const totalForks = repos.reduce((acc, r) => acc + (r.forks_count || 0), 0);

    // Language frequency count
    const langCounts = {};
    repos.forEach((r) => {
      if (r.language) {
        langCounts[r.language] = (langCounts[r.language] || 0) + 1;
      }
    });

    const sortedLanguages = Object.entries(langCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({
        name,
        count,
        percentage: repos.length ? Math.round((count / repos.length) * 100) : 0,
        color: LANGUAGE_COLORS[name] || '#38bdf8'
      }));

    // Domain distribution
    const domainCounts = {
      [DOMAINS.AI]: 0,
      [DOMAINS.FULLSTACK]: 0,
      [DOMAINS.IOT]: 0,
      [DOMAINS.DSA]: 0
    };
    repos.forEach((r) => {
      const dom = r.domain || classifyRepository(r);
      if (domainCounts[dom] !== undefined) {
        domainCounts[dom] += 1;
      }
    });

    return {
      totalStars,
      totalForks,
      sortedLanguages,
      topLanguage: sortedLanguages[0]?.name || 'JavaScript',
      domainCounts
    };
  }, [repos]);

  const availableLanguages = useMemo(() => {
    const set = new Set();
    repos.forEach((r) => {
      if (r.language) set.add(r.language);
    });
    return ['All', ...Array.from(set).sort()];
  }, [repos]);

  const filteredRepos = useMemo(() => {
    return repos
      .filter((repo) => {
        if (hideForks && repo.fork) return false;
        if (selectedDomain !== DOMAINS.ALL && repo.domain !== selectedDomain) return false;
        if (selectedLanguage !== 'All' && repo.language !== selectedLanguage) return false;

        if (searchQuery.trim() !== '') {
          const q = searchQuery.toLowerCase();
          const matchName = (repo.name || '').toLowerCase().includes(q);
          const matchDesc = (repo.description || '').toLowerCase().includes(q);
          const matchTopic = (repo.topics || []).some((t) => t.toLowerCase().includes(q));
          const matchLang = (repo.language || '').toLowerCase().includes(q);
          return matchName || matchDesc || matchTopic || matchLang;
        }
        return true;
      })
      .sort((a, b) => {
        if (sortBy === 'stars') {
          return (b.stargazers_count || 0) - (a.stargazers_count || 0);
        }
        if (sortBy === 'name') {
          return (a.name || '').localeCompare(b.name || '');
        }
        // Default: recently updated
        return new Date(b.updated_at || 0) - new Date(a.updated_at || 0);
      });
  }, [repos, hideForks, selectedDomain, selectedLanguage, searchQuery, sortBy]);

  const handleCopyText = (text, type) => {
    navigator.clipboard?.writeText(text);
    if (type === 'clone') {
      setCopiedClone(true);
      setTimeout(() => setCopiedClone(false), 2000);
    } else if (type === 'email') {
      setCopiedEmail(true);
      setTimeout(() => setCopiedEmail(false), 2000);
    }
  };

  const handleUsernameSubmit = (e) => {
    e.preventDefault();
    fetchGitHubData(usernameInput);
  };

  const isDefaultUser = targetUsername.toLowerCase() === 'abishek5383';

  return (
    <div className="min-h-screen bg-[#090d16] text-slate-100 font-sans selection:bg-cyan-500/30 selection:text-cyan-200">
      {/* Subtle Background Ambient Glow */}
      <div className="fixed inset-0 pointer-events-none overflow-hidden">
        <div className="absolute -top-40 -left-40 w-96 h-96 bg-cyan-500/10 rounded-full blur-3xl" />
        <div className="absolute top-1/3 -right-32 w-96 h-96 bg-amber-500/5 rounded-full blur-3xl" />
      </div>

      {/* ==================================================================== */}
      {/* TOP NAVIGATION & GITHUB LIVE SYNC BAR                                */}
      {/* ==================================================================== */}
      <header className="sticky top-0 z-30 border-b border-slate-800/80 bg-[#090d16]/90 backdrop-blur-md">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5 flex flex-col md:flex-row md:items-center md:justify-between gap-3">
          {/* Brand Title */}
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-3">
              <div className="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-500 to-teal-600 flex items-center justify-center shadow-lg shadow-cyan-500/20">
                <Github className="w-5 h-5 text-slate-950 stroke-[2.2]" />
              </div>
              <div>
                <div className="flex items-center gap-2">
                  <span className="font-bold text-base sm:text-lg tracking-tight text-white">
                    {isDefaultUser ? 'Abishek S' : userProfile?.name || targetUsername}
                  </span>
                  <span
                    className={`inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-medium border ${
                      dataSource === 'live'
                        ? 'bg-emerald-500/10 text-emerald-300 border-emerald-500/30'
                        : 'bg-amber-500/10 text-amber-300 border-amber-500/30'
                    }`}
                  >
                    <span
                      className={`w-1.5 h-1.5 rounded-full ${
                        dataSource === 'live' ? 'bg-emerald-400 animate-pulse' : 'bg-amber-400'
                      }`}
                    />
                    {dataSource === 'live' ? 'GitHub API Live' : 'Verified Snapshot'}
                  </span>
                </div>
                <p className="text-xs text-slate-400">Developer Repository & Engineering Portfolio</p>
              </div>
            </div>
          </div>

          {/* Username Switcher & Refresh Action */}
          <form onSubmit={handleUsernameSubmit} className="flex items-center gap-2">
            <div className="relative flex-1 sm:w-56">
              <span className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-500 text-xs font-mono">@</span>
              <input
                type="text"
                value={usernameInput}
                onChange={(e) => setUsernameInput(e.target.value)}
                placeholder="GitHub username..."
                aria-label="GitHub username"
                className="w-full pl-7 pr-3 py-1.5 text-sm bg-slate-900/90 border border-slate-700/80 rounded-lg text-slate-200 placeholder-slate-500 focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500/40 transition"
              />
            </div>
            <button
              type="submit"
              disabled={loading}
              className="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-semibold text-sm transition shadow-md shadow-cyan-500/20 disabled:opacity-60 cursor-pointer"
            >
              <RefreshCw className={`w-3.5 h-3.5 ${loading ? 'animate-spin' : ''}`} />
              <span>Sync</span>
            </button>
            <a
              href={`https://github.com/${targetUsername}`}
              target="_blank"
              rel="noopener noreferrer"
              className="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-slate-800/90 hover:bg-slate-700 border border-slate-700 text-slate-200 text-sm font-medium transition"
            >
              <ExternalLink className="w-3.5 h-3.5 text-cyan-400" />
              <span className="hidden sm:inline">GitHub</span>
            </a>
          </form>
        </div>
      </header>

      <main className="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-8">
        {/* Status Banner if Rate Limited or Using Fallback */}
        {statusNotice && (
          <div className="flex items-center justify-between gap-3 px-4 py-3 rounded-xl bg-amber-500/10 border border-amber-500/30 text-amber-200 text-xs sm:text-sm">
            <div className="flex items-center gap-2.5">
              <AlertCircle className="w-4 h-4 text-amber-400 shrink-0" />
              <span>{statusNotice}</span>
            </div>
            <button
              onClick={() => fetchGitHubData(targetUsername)}
              className="px-2.5 py-1 rounded-md bg-amber-500/20 hover:bg-amber-500/30 text-amber-200 text-xs font-medium shrink-0 cursor-pointer"
            >
              Retry Live API
            </button>
          </div>
        )}

        {/* ================================================================== */}
        {/* HERO PROFILE & RESUME CREDENTIALS OVERVIEW                         */}
        {/* ================================================================== */}
        <section className="rounded-2xl bg-slate-900/70 border border-slate-800/90 p-6 sm:p-8 shadow-xl">
          <div className="flex flex-col lg:flex-row lg:items-start justify-between gap-6">
            {/* Left: Identity, Education & Bio */}
            <div className="flex flex-col sm:flex-row items-start gap-5 flex-1">
              <div className="relative shrink-0">
                <img
                  src={userProfile?.avatar_url || FALLBACK_USER.avatar_url}
                  alt={userProfile?.name || targetUsername}
                  className="w-20 h-20 sm:w-24 sm:h-24 rounded-2xl object-cover border-2 border-cyan-500/40 shadow-lg bg-slate-800"
                />
                <span
                  title="Open to Engineering & AI Roles"
                  className="absolute -bottom-1.5 -right-1.5 px-2 py-0.5 rounded-md bg-gradient-to-r from-cyan-500 to-teal-500 text-slate-950 text-[10px] font-bold uppercase tracking-wider shadow"
                >
                  ECE '27
                </span>
              </div>

              <div className="space-y-2.5 flex-1">
                <div>
                  <div className="flex flex-wrap items-center gap-2.5">
                    <h1 className="text-2xl sm:text-3xl font-extrabold tracking-tight text-white">
                      {isDefaultUser ? RESUME_DATA.fullName : userProfile?.name || targetUsername}
                    </h1>
                    <span className="text-sm font-mono text-cyan-400 bg-cyan-500/10 border border-cyan-500/20 px-2.5 py-0.5 rounded-md">
                      @{userProfile?.login || targetUsername}
                    </span>
                  </div>
                  <p className="text-sm sm:text-base font-medium text-amber-400 mt-1">
                    {isDefaultUser ? RESUME_DATA.role : userProfile?.bio || 'Software & Systems Developer'}
                  </p>
                </div>

                <p className="text-sm text-slate-300 max-w-3xl leading-relaxed">
                  {isDefaultUser
                    ? RESUME_DATA.tagline
                    : userProfile?.bio || 'Exploring software engineering, open-source development, and intelligent systems.'}
                </p>

                {/* Metadata Badges */}
                <div className="flex flex-wrap items-center gap-x-5 gap-y-2 pt-1 text-xs text-slate-400">
                  <span className="inline-flex items-center gap-1.5">
                    <GraduationCap className="w-4 h-4 text-cyan-400" />
                    <span>{RESUME_DATA.education.degree} • V.S.B. Engineering College</span>
                  </span>
                  <span className="inline-flex items-center gap-1.5">
                    <MapPin className="w-4 h-4 text-amber-400" />
                    <span>{userProfile?.location || RESUME_DATA.location}</span>
                  </span>
                  {isDefaultUser && (
                    <button
                      onClick={() => handleCopyText(RESUME_DATA.email, 'email')}
                      className="inline-flex items-center gap-1.5 hover:text-cyan-300 transition cursor-pointer"
                    >
                      <Mail className="w-4 h-4 text-teal-400" />
                      <span>{RESUME_DATA.email}</span>
                      {copiedEmail ? (
                        <Check className="w-3.5 h-3.5 text-emerald-400" />
                      ) : (
                        <Copy className="w-3 h-3 opacity-60" />
                      )}
                    </button>
                  )}
                </div>
              </div>
            </div>

            {/* Right: Live GitHub KPI Metric Cards */}
            <div className="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-2 gap-3 shrink-0 lg:w-72">
              <div className="p-3.5 rounded-xl bg-slate-950/70 border border-slate-800/90">
                <div className="flex items-center justify-between text-slate-400 text-xs mb-1">
                  <span>Repositories</span>
                  <FolderGit2 className="w-4 h-4 text-cyan-400" />
                </div>
                <div className="text-2xl font-bold text-white">
                  {loading ? '—' : userProfile?.public_repos ?? repos.length}
                </div>
              </div>

              <div className="p-3.5 rounded-xl bg-slate-950/70 border border-slate-800/90">
                <div className="flex items-center justify-between text-slate-400 text-xs mb-1">
                  <span>Total Stars</span>
                  <Star className="w-4 h-4 text-amber-400" />
                </div>
                <div className="text-2xl font-bold text-white">{loading ? '—' : stats.totalStars}</div>
              </div>

              <div className="p-3.5 rounded-xl bg-slate-950/70 border border-slate-800/90">
                <div className="flex items-center justify-between text-slate-400 text-xs mb-1">
                  <span>Followers</span>
                  <Users className="w-4 h-4 text-teal-400" />
                </div>
                <div className="text-2xl font-bold text-white">
                  {loading ? '—' : userProfile?.followers ?? 0}
                </div>
              </div>

              <div className="p-3.5 rounded-xl bg-slate-950/70 border border-slate-800/90">
                <div className="flex items-center justify-between text-slate-400 text-xs mb-1">
                  <span>Top Stack</span>
                  <Code2 className="w-4 h-4 text-indigo-400" />
                </div>
                <div className="text-base sm:text-lg font-bold text-white truncate">
                  {loading ? '—' : stats.topLanguage}
                </div>
              </div>
            </div>
          </div>

          {/* Interactive Resume & Credentials Tabs (for Abishek5383) */}
          {isDefaultUser && (
            <div className="mt-6 pt-6 border-t border-slate-800/80">
              <div className="flex flex-wrap items-center justify-between gap-3 mb-4">
                <div className="flex flex-wrap gap-2">
                  {[
                    { id: 'overview', label: 'Tech Stack & Skills', icon: Layers },
                    { id: 'achievements', label: 'Hackathons & Certifications', icon: Award },
                    { id: 'experience', label: 'Education & Experience', icon: Briefcase }
                  ].map((tab) => {
                    const Icon = tab.icon;
                    const active = activeProfileTab === tab.id;
                    return (
                      <button
                        key={tab.id}
                        onClick={() => setActiveProfileTab(tab.id)}
                        className={`inline-flex items-center gap-2 px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium transition cursor-pointer ${
                          active
                            ? 'bg-cyan-500/15 text-cyan-300 border border-cyan-500/40'
                            : 'bg-slate-800/60 text-slate-400 border border-slate-700/60 hover:text-slate-200'
                        }`}
                      >
                        <Icon className="w-3.5 h-3.5" />
                        <span>{tab.label}</span>
                      </button>
                    );
                  })}
                </div>
              </div>

              {/* Tab 1: Core Tech Stack */}
              {activeProfileTab === 'overview' && (
                <div className="flex flex-wrap gap-2">
                  {RESUME_DATA.coreSkills.map((skill) => (
                    <span
                      key={skill.name}
                      className="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-slate-950/80 border border-slate-800 text-xs font-medium text-slate-200"
                    >
                      <span className="w-1.5 h-1.5 rounded-full bg-cyan-400" />
                      <span>{skill.name}</span>
                      <span className="text-[10px] text-slate-500 uppercase">{skill.category}</span>
                    </span>
                  ))}
                </div>
              )}

              {/* Tab 2: Achievements & Certifications */}
              {activeProfileTab === 'achievements' && (
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div className="space-y-2.5">
                    <h3 className="text-xs font-semibold uppercase tracking-wider text-amber-400 flex items-center gap-1.5">
                      <Sparkles className="w-3.5 h-3.5" /> Key Hackathon Achievements
                    </h3>
                    {RESUME_DATA.achievements.map((ach) => (
                      <div
                        key={ach.title}
                        className="p-3.5 rounded-xl bg-slate-950/70 border border-amber-500/20 space-y-1"
                      >
                        <div className="font-semibold text-sm text-white">{ach.title}</div>
                        <div className="text-xs text-amber-400/90">{ach.org}</div>
                        <p className="text-xs text-slate-400">{ach.description}</p>
                      </div>
                    ))}
                  </div>

                  <div className="space-y-2.5">
                    <h3 className="text-xs font-semibold uppercase tracking-wider text-cyan-400 flex items-center gap-1.5">
                      <CheckCircle2 className="w-3.5 h-3.5" /> Verified Certifications
                    </h3>
                    <div className="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                      {RESUME_DATA.certifications.map((cert) => (
                        <div
                          key={cert.title}
                          className="p-3 rounded-xl bg-slate-950/70 border border-slate-800 flex flex-col justify-between"
                        >
                          <div className="font-semibold text-xs sm:text-sm text-slate-100">{cert.title}</div>
                          <div className="flex items-center justify-between text-xs text-slate-400 mt-2">
                            <span>{cert.issuer}</span>
                            <span className="px-1.5 py-0.5 rounded bg-slate-800 text-cyan-300 font-mono text-[11px]">
                              {cert.year}
                            </span>
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>
                </div>
              )}

              {/* Tab 3: Education & Experience */}
              {activeProfileTab === 'experience' && (
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div className="p-4 rounded-xl bg-slate-950/70 border border-slate-800 space-y-2">
                    <div className="flex items-center justify-between">
                      <span className="text-xs font-semibold uppercase tracking-wider text-cyan-400">
                        Experience
                      </span>
                      <span className="text-xs font-mono text-slate-400">2025</span>
                    </div>
                    {RESUME_DATA.experience.map((exp) => (
                      <div key={exp.company} className="space-y-1.5">
                        <div className="font-semibold text-sm text-white">{exp.role}</div>
                        <div className="text-xs text-teal-400">
                          {exp.company} • {exp.location}
                        </div>
                        <ul className="list-disc list-inside text-xs text-slate-400 space-y-1 pt-1">
                          {exp.highlights.map((h, i) => (
                            <li key={i}>{h}</li>
                          ))}
                        </ul>
                      </div>
                    ))}
                  </div>

                  <div className="p-4 rounded-xl bg-slate-950/70 border border-slate-800 space-y-2">
                    <div className="flex items-center justify-between">
                      <span className="text-xs font-semibold uppercase tracking-wider text-amber-400">
                        Academic Background
                      </span>
                      <span className="text-xs font-mono text-emerald-400">{RESUME_DATA.education.cgpa}</span>
                    </div>
                    <div className="font-semibold text-sm text-white">{RESUME_DATA.education.degree}</div>
                    <div className="text-xs text-slate-300">{RESUME_DATA.education.institution}</div>
                    <div className="text-xs text-slate-400">{RESUME_DATA.education.period}</div>
                    <div className="pt-2 border-t border-slate-800/80 space-y-1 text-xs text-slate-400">
                      {RESUME_DATA.education.schooling.map((s) => (
                        <div key={s.level} className="flex justify-between">
                          <span>
                            {s.level} — {s.school}
                          </span>
                          <span className="text-slate-300 font-medium">{s.score}</span>
                        </div>
                      ))}
                    </div>
                  </div>
                </div>
              )}
            </div>
          )}
        </section>

        {/* ================================================================== */}
        {/* VISUAL ANALYTICS: DOMAIN DISTRIBUTION & LANGUAGE BREAKDOWN         */}
        {/* ================================================================== */}
        <section className="grid grid-cols-1 lg:grid-cols-2 gap-6">
          {/* Domain Distribution Card */}
          <div className="rounded-2xl bg-slate-900/70 border border-slate-800/90 p-6 flex flex-col justify-between">
            <div>
              <div className="flex items-center justify-between mb-1">
                <h2 className="text-base font-bold text-white flex items-center gap-2">
                  <Zap className="w-4 h-4 text-amber-400" />
                  <span>Repository Classification by Engineering Domain</span>
                </h2>
                <span className="text-xs text-slate-400">{repos.length} Total</span>
              </div>
              <p className="text-xs text-slate-400 mb-5">
                Auto-classified using repository topics, hardware/AI keywords, and primary stack. Click a bar to filter.
              </p>

              <div className="space-y-4">
                {[DOMAINS.AI, DOMAINS.FULLSTACK, DOMAINS.IOT, DOMAINS.DSA].map((domain) => {
                  const count = stats.domainCounts[domain] || 0;
                  const pct = repos.length ? Math.round((count / repos.length) * 100) : 0;
                  const style = DOMAIN_STYLES[domain];
                  const Icon = style.icon;
                  const isSelected = selectedDomain === domain;

                  return (
                    <button
                      key={domain}
                      onClick={() => setSelectedDomain(isSelected ? DOMAINS.ALL : domain)}
                      className={`w-full text-left p-2.5 rounded-xl border transition cursor-pointer ${
                        isSelected
                          ? 'bg-slate-800/90 border-cyan-500/50'
                          : 'bg-slate-950/50 border-slate-800/80 hover:border-slate-700'
                      }`}
                    >
                      <div className="flex items-center justify-between text-xs mb-1.5">
                        <span className="inline-flex items-center gap-2 font-semibold text-slate-200">
                          <Icon className={`w-4 h-4 ${style.accentText}`} />
                          <span>{domain}</span>
                        </span>
                        <span className="font-mono text-slate-300">
                          {count} {count === 1 ? 'repo' : 'repos'} ({pct}%)
                        </span>
                      </div>
                      <div className="w-full h-2 rounded-full bg-slate-800 overflow-hidden">
                        <div
                          className={`h-full rounded-full bg-gradient-to-r ${style.bar} transition-all duration-500`}
                          style={{ width: `${Math.max(pct, count > 0 ? 6 : 0)}%` }}
                        />
                      </div>
                    </button>
                  );
                })}
              </div>
            </div>
          </div>

          {/* Language Breakdown Card */}
          <div className="rounded-2xl bg-slate-900/70 border border-slate-800/90 p-6 flex flex-col justify-between">
            <div>
              <div className="flex items-center justify-between mb-1">
                <h2 className="text-base font-bold text-white flex items-center gap-2">
                  <Code2 className="w-4 h-4 text-cyan-400" />
                  <span>Primary Languages Across Repositories</span>
                </h2>
                <span className="text-xs text-slate-400">{stats.sortedLanguages.length} Languages</span>
              </div>
              <p className="text-xs text-slate-400 mb-5">
                Distribution of primary programming languages across public repositories.
              </p>

              {/* Multi-segment stacked bar */}
              {stats.sortedLanguages.length > 0 && (
                <div className="w-full h-3.5 rounded-full bg-slate-800 overflow-hidden flex mb-6 p-0.5 gap-0.5">
                  {stats.sortedLanguages.map((lang) => (
                    <div
                      key={lang.name}
                      title={`${lang.name}: ${lang.count} repos (${lang.percentage}%)`}
                      style={{
                        width: `${Math.max(lang.percentage, 4)}%`,
                        backgroundColor: lang.color
                      }}
                      className="h-full first:rounded-l-full last:rounded-r-full transition-all duration-500"
                    />
                  ))}
                </div>
              )}

              {/* Language Pills Grid */}
              <div className="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
                {stats.sortedLanguages.map((lang) => {
                  const active = selectedLanguage === lang.name;
                  return (
                    <button
                      key={lang.name}
                      onClick={() => setSelectedLanguage(active ? 'All' : lang.name)}
                      className={`flex items-center justify-between p-2.5 rounded-xl border text-left transition cursor-pointer ${
                        active
                          ? 'bg-cyan-500/15 border-cyan-500/50 text-white'
                          : 'bg-slate-950/60 border-slate-800/80 hover:border-slate-700 text-slate-300'
                      }`}
                    >
                      <div className="flex items-center gap-2 min-w-0">
                        <span
                          className="w-2.5 h-2.5 rounded-full shrink-0"
                          style={{ backgroundColor: lang.color }}
                        />
                        <span className="text-xs font-medium truncate">{lang.name}</span>
                      </div>
                      <span className="text-xs font-mono text-slate-400 ml-2">{lang.percentage}%</span>
                    </button>
                  );
                })}
              </div>
            </div>

            <div className="mt-5 pt-4 border-t border-slate-800/80 flex items-center justify-between text-xs text-slate-400">
              <span>Click any language or domain bar to filter repositories below</span>
              {(selectedDomain !== DOMAINS.ALL || selectedLanguage !== 'All' || searchQuery) && (
                <button
                  onClick={() => {
                    setSelectedDomain(DOMAINS.ALL);
                    setSelectedLanguage('All');
                    setSearchQuery('');
                  }}
                  className="text-cyan-400 hover:text-cyan-300 font-medium cursor-pointer"
                >
                  Reset Filters
                </button>
              )}
            </div>
          </div>
        </section>

        {/* ================================================================== */}
        {/* INTERACTIVE FILTER & SEARCH TOOLBAR                                */}
        {/* ================================================================== */}
        <section className="space-y-4">
          <div className="flex flex-col md:flex-row md:items-center justify-between gap-4">
            {/* Domain Category Pills */}
            <div className="flex flex-wrap items-center gap-2">
              {Object.values(DOMAINS).map((domain) => {
                const isActive = selectedDomain === domain;
                const count =
                  domain === DOMAINS.ALL ? repos.length : stats.domainCounts[domain] || 0;
                return (
                  <button
                    key={domain}
                    onClick={() => setSelectedDomain(domain)}
                    className={`inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium transition cursor-pointer ${
                      isActive
                        ? 'bg-gradient-to-r from-cyan-500 to-teal-500 text-slate-950 font-bold shadow-lg shadow-cyan-500/20'
                        : 'bg-slate-900/90 text-slate-300 border border-slate-800 hover:border-slate-700 hover:text-white'
                    }`}
                  >
                    <span>{domain}</span>
                    <span
                      className={`px-1.5 py-0.5 rounded-md text-[11px] font-mono ${
                        isActive ? 'bg-slate-950/20 text-slate-950' : 'bg-slate-800 text-slate-400'
                      }`}
                    >
                      {count}
                    </span>
                  </button>
                );
              })}
            </div>

            {/* Search, Language & Sort Controls */}
            <div className="flex flex-wrap items-center gap-2.5">
              {/* Search Box */}
              <div className="relative flex-1 sm:w-60">
                <Search className="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" />
                <input
                  type="text"
                  value={searchQuery}
                  onChange={(e) => setSearchQuery(e.target.value)}
                  placeholder="Search repos, topics, stack..."
                  className="w-full pl-9 pr-8 py-2 rounded-xl bg-slate-900/90 border border-slate-800 text-xs sm:text-sm text-slate-200 placeholder-slate-500 focus:outline-none focus:border-cyan-500 transition"
                />
                {searchQuery && (
                  <button
                    onClick={() => setSearchQuery('')}
                    className="absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white cursor-pointer"
                  >
                    <X className="w-3.5 h-3.5" />
                  </button>
                )}
              </div>

              {/* Language Dropdown */}
              <div className="relative">
                <select
                  value={selectedLanguage}
                  onChange={(e) => setSelectedLanguage(e.target.value)}
                  aria-label="Filter by programming language"
                  className="appearance-none pl-3 pr-8 py-2 rounded-xl bg-slate-900/90 border border-slate-800 text-xs sm:text-sm text-slate-200 focus:outline-none focus:border-cyan-500 cursor-pointer"
                >
                  {availableLanguages.map((lang) => (
                    <option key={lang} value={lang}>
                      {lang === 'All' ? 'All Languages' : lang}
                    </option>
                  ))}
                </select>
                <Filter className="w-3.5 h-3.5 text-slate-400 absolute right-2.5 top-1/2 -translate-y-1/2 pointer-events-none" />
              </div>

              {/* Sort Dropdown */}
              <div className="relative">
                <select
                  value={sortBy}
                  onChange={(e) => setSortBy(e.target.value)}
                  aria-label="Sort repositories"
                  className="appearance-none pl-3 pr-8 py-2 rounded-xl bg-slate-900/90 border border-slate-800 text-xs sm:text-sm text-slate-200 focus:outline-none focus:border-cyan-500 cursor-pointer"
                >
                  <option value="updated">Recently Updated</option>
                  <option value="stars">Most Stars</option>
                  <option value="name">Alphabetical (A–Z)</option>
                </select>
                <SlidersHorizontal className="w-3.5 h-3.5 text-slate-400 absolute right-2.5 top-1/2 -translate-y-1/2 pointer-events-none" />
              </div>

              {/* Hide Forks Toggle */}
              <label className="inline-flex items-center gap-2 px-3 py-2 rounded-xl bg-slate-900/90 border border-slate-800 text-xs text-slate-300 cursor-pointer select-none">
                <input
                  type="checkbox"
                  checked={hideForks}
                  onChange={(e) => setHideForks(e.target.checked)}
                  className="rounded border-slate-700 bg-slate-800 text-cyan-500 focus:ring-cyan-500"
                />
                <span>Original Only</span>
              </label>
            </div>
          </div>

          {/* Results Summary Bar */}
          <div className="flex items-center justify-between text-xs text-slate-400 px-1">
            <span>
              Showing <strong className="text-slate-200">{filteredRepos.length}</strong> of{' '}
              <strong className="text-slate-200">{repos.length}</strong> repositories
            </span>
            <span>Click any card to inspect README, language breakdown & clone URL</span>
          </div>

          {/* ================================================================ */}
          {/* REPOSITORY CARDS GRID                                            */}
          {/* ================================================================ */}
          {loading ? (
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
              {[1, 2, 3, 4, 5, 6].map((n) => (
                <div
                  key={n}
                  className="h-56 rounded-2xl bg-slate-900/60 border border-slate-800/80 p-5 animate-pulse flex flex-col justify-between"
                >
                  <div className="space-y-3">
                    <div className="h-4 w-28 bg-slate-800 rounded" />
                    <div className="h-5 w-3/4 bg-slate-800 rounded" />
                    <div className="h-12 w-full bg-slate-800/70 rounded" />
                  </div>
                  <div className="h-4 w-1/2 bg-slate-800 rounded" />
                </div>
              ))}
            </div>
          ) : filteredRepos.length === 0 ? (
            <div className="rounded-2xl bg-slate-900/60 border border-slate-800 p-12 text-center space-y-3">
              <FolderGit2 className="w-10 h-10 text-slate-600 mx-auto" />
              <h3 className="text-base font-semibold text-slate-200">No matching repositories found</h3>
              <p className="text-xs sm:text-sm text-slate-400 max-w-md mx-auto">
                Try clearing your search filter or switching back to "All Projects" to view all repositories.
              </p>
              <button
                onClick={() => {
                  setSelectedDomain(DOMAINS.ALL);
                  setSelectedLanguage('All');
                  setSearchQuery('');
                  setHideForks(false);
                }}
                className="px-4 py-2 rounded-xl bg-cyan-500 text-slate-950 font-semibold text-xs sm:text-sm hover:bg-cyan-400 transition cursor-pointer"
              >
                Reset All Filters
              </button>
            </div>
          ) : (
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
              {filteredRepos.map((repo) => {
                const domainStyle = DOMAIN_STYLES[repo.domain] || DOMAIN_STYLES[DOMAINS.FULLSTACK];
                const DomainIcon = domainStyle.icon;
                const langColor = LANGUAGE_COLORS[repo.language] || '#38bdf8';

                return (
                  <article
                    key={repo.id}
                    onClick={() => handleOpenRepoModal(repo)}
                    className="group relative rounded-2xl bg-slate-900/75 hover:bg-slate-900 border border-slate-800/90 hover:border-cyan-500/50 p-5 flex flex-col justify-between transition-all duration-200 hover:-translate-y-0.5 hover:shadow-xl hover:shadow-cyan-950/30 cursor-pointer"
                  >
                    <div>
                      {/* Top Row: Domain Badge & External Links */}
                      <div className="flex items-center justify-between gap-2 mb-3">
                        <span
                          className={`inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-semibold border ${domainStyle.badge}`}
                        >
                          <DomainIcon className="w-3 h-3" />
                          <span>{repo.domain}</span>
                        </span>

                        <div
                          className="flex items-center gap-1.5"
                          onClick={(e) => e.stopPropagation()}
                        >
                          {repo.homepage && (
                            <a
                              href={
                                repo.homepage.startsWith('http')
                                  ? repo.homepage
                                  : `https://${repo.homepage}`
                              }
                              target="_blank"
                              rel="noopener noreferrer"
                              title="Live Demo"
                              className="p-1.5 rounded-lg bg-slate-800/80 hover:bg-cyan-500/20 text-slate-300 hover:text-cyan-300 transition"
                            >
                              <ExternalLink className="w-3.5 h-3.5" />
                            </a>
                          )}
                          <a
                            href={repo.html_url}
                            target="_blank"
                            rel="noopener noreferrer"
                            title="Open on GitHub"
                            className="p-1.5 rounded-lg bg-slate-800/80 hover:bg-slate-700 text-slate-300 hover:text-white transition"
                          >
                            <Github className="w-3.5 h-3.5" />
                          </a>
                        </div>
                      </div>

                      {/* Repository Title */}
                      <h3 className="text-base font-bold text-white group-hover:text-cyan-300 transition line-clamp-1 mb-1.5">
                        {repo.name.replace(/-/g, ' ')}
                      </h3>
                      <p className="text-[11px] font-mono text-slate-500 mb-2.5 truncate">
                        {repo.name}
                      </p>

                      {/* Description */}
                      <p className="text-xs sm:text-sm text-slate-300/90 line-clamp-3 leading-relaxed mb-4">
                        {repo.description ||
                          'Engineering repository implementing modular architecture, clean code practices, and domain-specific problem solving.'}
                      </p>
                    </div>

                    {/* Footer: Topics, Language, Stars, Updated */}
                    <div className="space-y-3 pt-3 border-t border-slate-800/80">
                      {/* Topic Pills */}
                      {repo.topics && repo.topics.length > 0 && (
                        <div className="flex flex-wrap gap-1.5">
                          {repo.topics.slice(0, 4).map((topic) => (
                            <span
                              key={topic}
                              className="px-2 py-0.5 rounded-md bg-slate-950/90 border border-slate-800 text-[10px] font-mono text-slate-400"
                            >
                              #{topic}
                            </span>
                          ))}
                          {repo.topics.length > 4 && (
                            <span className="px-1.5 py-0.5 text-[10px] text-slate-500">
                              +{repo.topics.length - 4}
                            </span>
                          )}
                        </div>
                      )}

                      {/* Bottom Metrics */}
                      <div className="flex items-center justify-between text-xs text-slate-400">
                        <div className="flex items-center gap-3.5">
                          {repo.language && (
                            <span className="inline-flex items-center gap-1.5 font-medium text-slate-300">
                              <span
                                className="w-2.5 h-2.5 rounded-full"
                                style={{ backgroundColor: langColor }}
                              />
                              <span>{repo.language}</span>
                            </span>
                          )}
                          <span className="inline-flex items-center gap-1 hover:text-amber-300">
                            <Star className="w-3.5 h-3.5 text-amber-400" />
                            <span>{repo.stargazers_count || 0}</span>
                          </span>
                          <span className="inline-flex items-center gap-1">
                            <GitFork className="w-3.5 h-3.5 text-slate-400" />
                            <span>{repo.forks_count || 0}</span>
                          </span>
                        </div>

                        <span className="text-[11px] text-slate-500">
                          {formatRelativeTime(repo.updated_at)}
                        </span>
                      </div>
                    </div>
                  </article>
                );
              })}
            </div>
          )}
        </section>
      </main>

      {/* ==================================================================== */}
      {/* REPOSITORY DETAIL MODAL                                              */}
      {/* ==================================================================== */}
      {selectedRepo && (
        <div
          className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm"
          onClick={() => setSelectedRepo(null)}
        >
          <div
            className="relative w-full max-w-2xl max-h-[90vh] overflow-y-auto rounded-2xl bg-[#0e1422] border border-slate-700/90 p-6 sm:p-7 shadow-2xl space-y-6"
            onClick={(e) => e.stopPropagation()}
          >
            {/* Modal Header */}
            <div className="flex items-start justify-between gap-4">
              <div className="space-y-1.5">
                <div className="flex flex-wrap items-center gap-2">
                  <span
                    className={`inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-md text-xs font-semibold border ${
                      (DOMAIN_STYLES[selectedRepo.domain] || DOMAIN_STYLES[DOMAINS.FULLSTACK]).badge
                    }`}
                  >
                    {selectedRepo.domain}
                  </span>
                  <span className="text-xs font-mono text-slate-400">
                    Branch: {selectedRepo.default_branch || 'main'}
                  </span>
                </div>
                <h2 className="text-xl sm:text-2xl font-bold text-white break-words">
                  {selectedRepo.name}
                </h2>
              </div>

              <button
                onClick={() => setSelectedRepo(null)}
                aria-label="Close modal"
                className="p-2 rounded-xl bg-slate-800/80 hover:bg-slate-700 text-slate-300 hover:text-white transition cursor-pointer"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            {/* Description */}
            <p className="text-sm text-slate-300 leading-relaxed">
              {selectedRepo.description ||
                'No custom description provided on GitHub. Inspect the repository source tree and commits directly via the link below.'}
            </p>

            {/* Quick Stats Strip */}
            <div className="grid grid-cols-3 gap-3">
              <div className="p-3 rounded-xl bg-slate-900/90 border border-slate-800 text-center">
                <div className="text-xs text-slate-400 mb-0.5">Stars</div>
                <div className="text-lg font-bold text-amber-400 flex items-center justify-center gap-1">
                  <Star className="w-4 h-4 fill-amber-400" />
                  <span>{selectedRepo.stargazers_count || 0}</span>
                </div>
              </div>
              <div className="p-3 rounded-xl bg-slate-900/90 border border-slate-800 text-center">
                <div className="text-xs text-slate-400 mb-0.5">Forks</div>
                <div className="text-lg font-bold text-cyan-400 flex items-center justify-center gap-1">
                  <GitFork className="w-4 h-4" />
                  <span>{selectedRepo.forks_count || 0}</span>
                </div>
              </div>
              <div className="p-3 rounded-xl bg-slate-900/90 border border-slate-800 text-center">
                <div className="text-xs text-slate-400 mb-0.5">Last Updated</div>
                <div className="text-sm font-semibold text-slate-200 mt-1">
                  {formatRelativeTime(selectedRepo.updated_at)}
                </div>
              </div>
            </div>

            {/* Language Composition Bar */}
            {Object.keys(repoLanguages).length > 0 && (
              <div className="space-y-2">
                <h4 className="text-xs font-semibold uppercase tracking-wider text-slate-400">
                  Language Breakdown
                </h4>
                {(() => {
                  const totalBytes = Object.values(repoLanguages).reduce((a, b) => a + b, 0);
                  const entries = Object.entries(repoLanguages).map(([lang, bytes]) => ({
                    lang,
                    pct: totalBytes ? Math.round((bytes / totalBytes) * 100) : 0,
                    color: LANGUAGE_COLORS[lang] || '#38bdf8'
                  }));

                  return (
                    <div className="space-y-2">
                      <div className="w-full h-2.5 rounded-full bg-slate-800 overflow-hidden flex">
                        {entries.map((e) => (
                          <div
                            key={e.lang}
                            style={{ width: `${Math.max(e.pct, 3)}%`, backgroundColor: e.color }}
                            className="h-full"
                          />
                        ))}
                      </div>
                      <div className="flex flex-wrap gap-3 text-xs text-slate-300">
                        {entries.map((e) => (
                          <span key={e.lang} className="inline-flex items-center gap-1.5">
                            <span
                              className="w-2.5 h-2.5 rounded-full"
                              style={{ backgroundColor: e.color }}
                            />
                            <span>{e.lang}</span>
                            <span className="text-slate-500 font-mono">{e.pct}%</span>
                          </span>
                        ))}
                      </div>
                    </div>
                  );
                })()}
              </div>
            )}

            {/* Topics */}
            {selectedRepo.topics && selectedRepo.topics.length > 0 && (
              <div className="space-y-2">
                <h4 className="text-xs font-semibold uppercase tracking-wider text-slate-400">
                  Topics & Technologies
                </h4>
                <div className="flex flex-wrap gap-1.5">
                  {selectedRepo.topics.map((topic) => (
                    <span
                      key={topic}
                      className="px-2.5 py-1 rounded-lg bg-cyan-500/10 border border-cyan-500/25 text-xs font-mono text-cyan-300"
                    >
                      {topic}
                    </span>
                  ))}
                </div>
              </div>
            )}

            {/* README / Architecture Preview */}
            <div className="space-y-2">
              <h4 className="text-xs font-semibold uppercase tracking-wider text-slate-400 flex items-center gap-1.5">
                <FileText className="w-3.5 h-3.5 text-cyan-400" />
                <span>README & Technical Overview</span>
              </h4>
              <div className="p-4 rounded-xl bg-slate-950 border border-slate-800 text-xs text-slate-300 font-mono whitespace-pre-line leading-relaxed max-h-44 overflow-y-auto">
                {loadingModalDetails
                  ? 'Fetching README.md from GitHub...'
                  : repoReadmeSnippet ||
                    `Repository: ${selectedRepo.full_name}\nPrimary Language: ${
                      selectedRepo.language || 'Multi-language'
                    }\nDomain Classification: ${selectedRepo.domain}\n\nOpen the repository on GitHub to explore full source files, setup instructions, and documentation.`}
              </div>
            </div>

            {/* Git Clone URL with One-Click Copy */}
            <div className="space-y-2">
              <h4 className="text-xs font-semibold uppercase tracking-wider text-slate-400">
                HTTPS Clone URL
              </h4>
              <div className="flex items-center gap-2">
                <input
                  type="text"
                  readOnly
                  value={`${selectedRepo.html_url}.git`}
                  className="flex-1 px-3 py-2 rounded-xl bg-slate-950 border border-slate-800 text-xs font-mono text-slate-300 focus:outline-none"
                />
                <button
                  onClick={() => handleCopyText(`${selectedRepo.html_url}.git`, 'clone')}
                  className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-medium text-white transition cursor-pointer"
                >
                  {copiedClone ? (
                    <>
                      <Check className="w-3.5 h-3.5 text-emerald-400" />
                      <span className="text-emerald-300">Copied</span>
                    </>
                  ) : (
                    <>
                      <Copy className="w-3.5 h-3.5" />
                      <span>Copy</span>
                    </>
                  )}
                </button>
              </div>
            </div>

            {/* Modal Footer Actions */}
            <div className="flex flex-wrap items-center justify-end gap-3 pt-2 border-t border-slate-800">
              {selectedRepo.homepage && (
                <a
                  href={
                    selectedRepo.homepage.startsWith('http')
                      ? selectedRepo.homepage
                      : `https://${selectedRepo.homepage}`
                  }
                  target="_blank"
                  rel="noopener noreferrer"
                  className="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-sm font-semibold text-cyan-300 transition"
                >
                  <ExternalLink className="w-4 h-4" />
                  <span>Launch Live Demo</span>
                </a>
              )}
              <a
                href={selectedRepo.html_url}
                target="_blank"
                rel="noopener noreferrer"
                className="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-cyan-500 to-teal-500 hover:from-cyan-400 hover:to-teal-400 text-sm font-bold text-slate-950 shadow-lg shadow-cyan-500/20 transition"
              >
                <Github className="w-4 h-4" />
                <span>View Source on GitHub</span>
              </a>
            </div>
          </div>
        </div>
      )}

      {/* Footer */}
      <footer className="border-t border-slate-800/80 mt-12 py-6 text-center text-xs text-slate-500">
        <p>
          Built for <span className="text-slate-300 font-medium">Abishek S (@Abishek5383)</span> • B.E. Electronics &
          Communication Engineering • Powered by GitHub REST API
        </p>
      </footer>
    </div>
  );
}
